You can use Contact Store to retrieve any information that is linked to any contact of the device. Such information could be phone numbers, e-mails, postal addresses and others. 

## Contact Columns

Information that can be queried can be found in the [ContactColumn](https://github.com/alexstyl/contactstore/blob/main/library/src/main/java/com/alexstyl/contactstore/ContactColumn.kt) class. 

Each contact query will always return some standard information that does not require any columns to be specified. What you get for free is a contact's display name, their contact ID and whether they are starred or not.

The following sample returns a list of all contacts in the device. Each contact will contain an id, a display name and whether they are starred or not:

```kotlin
val store = ContactStore.newInstance(application)

store.fetchContacts()
    .collect { contacts ->
        val contactString = contacts.joinToString(", ") {
            "DisplayName = ${it.displayName}, isStarred = ${it.isStarred}, id = ${it.contactId}"
        }
        println("Contacts emitted: $contactString")
    }
```

### Querying standard columns

You can receive more information about each contact by specifying the columns you need. The example below queries the structured names and phones of all contacts of the device:

```kotlin
val store = ContactStore.newInstance(application)

store.fetchContacts(
    columnsToFetch = listOf(
        ContactColumn.NAMES,
        ContactColumn.PHONES
    )
)
    .collect { contacts ->
        val contactString = contacts.joinToString(", ") {
            "DisplayName = ${it.displayName}, isStarred = ${it.isStarred}, id = ${it.contactId}, phones = ${it.phones}, mails = ${it.mails}"
        }
        println("Contacts emitted: $contactString")

    }
```

All the columns of the original contacts API are available:

| CommonDataKinds | ContactColumn | Contact's field(s) populated |
| --- | --- | --- | 
| Phone | Phones | phones |
| Email | Mails | mails |
| Event | Events | events |
| GroupMembership | GroupMembership | groups |
| Note | Note | note |
| StructuredPostal | PostalAddresses | postalAddresses |
| Photo | Image | imageData |
| StructuredName | Names | prefix, firstName, middleName, lastName, suffix, phoneticFirstName, phoneticMiddleName, phoneticLastName |
| SipAddress | SipAddresses | sipAddresses |
| Relation | Relations | relations |
| Organization | Organization | organization, jobTitle |
| Nickname | Nickname | nickname |
| Im | ImAddresses | imAddresses |
| Website | WebAddresses | webAddresses |


## Contact Lookup

There are multiple ways to lookup contacts using contact store. The `ContactStore#fetchContacts()` function receives a [ContactPredicate](https://github.com/alexstyl/contactstore/blob/main/library/src/main/java/com/alexstyl/contactstore/ContactPredicate.kt).

Any contact matching the predicate will be returned. 

Fetching all details of a specific contact (i.e for a Contact Details screen) might look like this:

```kotlin
val store = ContactStore.newInstance(application)

store.fetchContacts(
    predicate = ContactLookup(
        inContactIds = listOf(contactId)
    ),
    columnsToFetch = listOf(
        ContactColumn.Phones,
        ContactColumn.Mails,
        ContactColumn.Note,
        ContactColumn.Events,
        ContactColumn.PostalAddresses,
        ContactColumn.Image,
        ContactColumn.Names,
        ContactColumn.Nickname,
        ContactColumn.WebAddresses,
        ContactColumn.Organization,
        ContactColumn.GroupMemberships
    )
)
    .collect { contacts ->
        val contact = contacts.firstOrNull()
        if (contact == null) {
            // Contact not found
        } else {
            // Update your screen using contact
        }
    }

```

You are not limited by looking up contacts by IDs. Other provided predicates allow you to query for contact's names, phones numbers and emails.