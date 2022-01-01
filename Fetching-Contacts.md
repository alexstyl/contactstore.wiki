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
| [Phone](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone) | Phones | phones |
| [Email](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Email) | Mails | mails |
| [Event](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Event) | Events | events |
| [GroupMembership](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.GroupMembership) | GroupMembership | groups |
| [Note](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Note) | Note | note |
| [StructuredPostal](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal) | PostalAddresses | postalAddresses |
| [Photo](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Photo) | Image | imageData |
| [StructuredName](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredName) | Names | prefix, firstName, middleName, lastName, suffix, phoneticFirstName, phoneticMiddleName, phoneticLastName |
| [SipAddresses](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.SipAddress) | SipAddresses | sipAddresses |
| [Relations](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Relation) | Relations | relations |
| [Organization](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Organization) | Organization | organization, jobTitle |
| [Nickname](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Nickname) | Nickname | nickname |
| [ImAddresses](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Im) | ImAddresses | imAddresses |
| [WebAddresses](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Website) | WebAddresses | webAddresses |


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