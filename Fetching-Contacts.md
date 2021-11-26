You can use ContactStore to retrieve any information that is linked to any contact of the device. Such information could be phone numbers, e-mails, postal addresses and others. 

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