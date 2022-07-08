# Business rules

Here are the business rules of the front apps manager.

### BR1

As a **CloudMember**, when I use an **Application**, I want the app-manager to give me the URL to the right **ApplicationVersion** so that I can enjoy the latest features.

### BR2

As an **Administrator** when I use the admin interface, I want to see all available **Application**s so that I can select an **Application** to manage.

### BR3

As an **Administrator**, when I use the admin interface of an **Application**, I want to see which **CloudMember** has access to an **ApplicationVersion**.

### BR4

As an **Administrator**, when I use the admin interface of an **Application**, I want to choose what **ApplicationVersion** to use for a given **Audience**.

**Audience** can consist in the following values:

- All cloud and members
- All members on cloud ABC
- Member 123 of cloud ABC

### BR5

As a **CloudMember** when the **Administrator** has assigned me to an **ApplicationVersion**, then [BR1](#BR1) gives me the **ApplicationVersion** I am assigned to.

### BR6

As an **Administrator**, when I am selecting the **Audience** of an **Application**, I want to get the list of available **Cloud**s or a special item to select `"All clouds"` so that I can grant access to the **Application** to a premium cloud set.

### BR7

As an **Administrator**, when I am selecting the **Audience** of an **Application** on a list of **Cloud**s, I want to get the list of available **CloudMembers** or a special item to select `"All members"` so that I can grant access to the **Application** to a set of beta testers.

### BR8

When a new **ApplicationVersion** is `released`, I want the system to feature it in admin interfaces.

### BR9

As a **CloudMember**, when the **Application** I use is `updated`, I want the front-end manager to grant me access to the latest available **ApplicationVersion**.

### BR10

An **ApplicationVersion** is `"available"` when:

- its `dependencies` are `"available"`
- there is no **Audience** configuration forcing the use of a specific version

### BR11
When micro-service receives the "user.anonymization.start" signal, it must delete all references to event's user.


# Domain words

As you could read above, the following words are considered domain specific words and will be used in the service implementation

- Application

An application is bound to a repository and is systematically bound to a ReactJS project.

An application features a name and a list of versions.

- Application Version

For each application, you can have multiple versions often reflected by git tags or build-numbers.

An application version features: 

    * a URL
    * a release number (often in the format 1.2.3 bit this is no obligation, you must expect to find various versionning principles. Semver, dateversioning etc).
    * a release date
    * a list of `dependencies` to other apps+version


- Dependency

Consists of a couple of Application + ApplicationVersion.

If your app has no dependency, it's considered available unless an Audience has been set on your application.

- CloudMember

It's a person who can connect to SharingCloud monolith app and use our services. It's the users database counterpart in our system.

A CloudMember features:

    * monolith user ID, UUID and email
    * a display name
    * a cloud


- Administrator

Person in charge of selecting what app to feature and when...

- Cloud

It's sharingcloud direct clients. Often a company or a division of a company.
Clouds have a name

- Audience

List of Clouds and CloudMembers assigned to a specific version of an Application.

An Audience features:

    * cloud
    * members list
    * application version
    * application


# Listened events

This micro service is listening to specific events

- front-end app released=> see BR8
- front-end app updated => see BR9
- user.anonymization.start => see BR11

# Triggered events
None at the moment.