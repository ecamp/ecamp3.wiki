The API backend of eCamp v3 is based on [API platform](https://api-platform.com/), which is the API solution of the [Symfony](https://symfony.com/) PHP framework.

At its core, Symfony is an MVC framework. However, API platform builds on that and solves most repetitive coding tasks for us. We don't have to (and indeed [shouldn't](https://api-platform.com/docs/core/controllers/)) write any custom controllers or actions. Instead, we simply create our entity classes (anything that is saved into the database, such as Users, Camps, Activities, etc.) and configure how these entities behave in the API via annotations / PHP 8 attributes. From there, API platform automatically generates the API and the Swagger API documentation.

For further customization, API platform allows us to change it's behaviour in [various places](https://api-platform.com/docs/core/extending/). Here is a rough visualization of the pipeline that requests in API platform run through. All colored steps can be customized, but are already implemented in their basic form.
![API platform rough pipeline overview](https://user-images.githubusercontent.com/7566995/119509969-68139500-bd71-11eb-8657-dad64088c277.png)

**Green**: Security Rules (ACL). Are declared as PHP 8 attributes on the entity classes:
```php
#[ApiResource(
    collectionOperations: [
        'get' => ['security' => 'is_fully_authenticated()'],
        'post' => [
            'security' => 'true', // allow unauthenticated clients to create (register) users
        ],
    ],
    itemOperations: [
        'get' => ['security' => 'is_granted("ROLE_ADMIN") or object == user'],
        'patch' => ['security' => 'is_granted("ROLE_ADMIN") or object == user'],
        'delete' => ['security' => 'is_granted("ROLE_ADMIN") and !object.ownsCamps()'],
    ]
)]
class User extends BaseEntity { // ...
```

**Blue**: Normalizers and denormalizers. Convert between entities and payload PHP arrays. The PHP arrays are still independent of the actual Format that the API returns (HAL JSON, JSON+LD, GraphQL, ...). The conversion from and to these final formats are done by separate, format-specific decoders and encoders, which are not shown on the diagram because most of the time, this does not need to be customized.

**Yellow**: InputFilters and validations. Input filters help us to e.g. remove whitespace from the beginning and end of fields, while validations allow us to check that a payload sent to the API makes sense from a business logic perspective. These are declared as PHP 8 attributes directly on the entities' properties. Validation rules are also automatically displayed in the swagger [API docs](api).
```php
    /**
     * Unique email of the user.
     *
     * @ORM\Column(type="string", length=64, nullable=false, unique=true)
     */
    #[InputFilter\Trim]
    #[Assert\NotBlank]
    #[Assert\Email]
    #[ApiProperty(example: 'bi-pi@example.com')]
    private ?string $email = null;
```

**Purple**: DataPersisters and DataProviders. These are responsible for storing and loading data into and from the database, or any other place such as a message queue or an external API. They are also useful places to put business logic that runs after validation, such as creating a material list for a new camp collaborator.

### Time zones
In eCamp v3, we have so far made the assumption that camps never transcend timezones or daylight saving time transitions, i.e. the whole camp is always in the same time zone. This is because handling everything to do with timezones and daylight saving time would introduce a lot of complexity for handling things correctly (in a mathematical sense) for only a small fraction of users, while being potentially unintuitive for others.
> :bulb: Example: Imagine you are planning a camp in Switzerland, and during the planning process you go on holiday in a country with another time zone. The mathematically correct thing to do would be if eCamp v3 displayed the activities in your camp shifted by the time zone difference, while you are in the foreign country. E.g. an activity scheduled for 9am - 10am could be displayed in the early morning or in the afternoon, depending on where on earth you currently reside. Even worse: If you are in a time zone far enough off of your home, some schedule entries could potentially be rendered off the picasso (on the day before the first of your camp, or on the day after the last). Also, the picasso would have to do special shenanigans for activities taking place across a daylight saving transition. We often use Google Calendar as an example on how our picasso should look, and as an international business tool they actually do all this. But for many users in our target group, this could be very confusing and unexpected.

For this reason, in the API, any time zone information in any timestamp field is actively discarded while saving, and the fields are all regarded and output as UTC time. Any applications consuming the API should ignore the UTC time zone and only consider the time of day in the timestamps for displaying them to users.

### More information
For more information, see the [documentation](https://api-platform.com/docs/distribution/) as well as the excellent [SymfonyCasts](https://symfonycasts.com/tracks/symfony#api-development) about API platform. While not all SymfonyCasts videos are free to watch, the transcripts are all free to read. They are also sometimes a little outdated because API platform has been developed further, but most of the time there are hints in the transcript if that is the case. Also, we try to link to relevant documentation in the commit messages when we introduce new concepts.