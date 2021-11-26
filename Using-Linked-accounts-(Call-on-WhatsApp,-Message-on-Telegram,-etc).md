You can use Contact Store to fetch information about a contact's linked accounts. This can be used to allow your app to start a call on WhatsApp, open someone's conversation on Telegram and more.

## Fetching a contact's linked accounts

Similar to fetching a contact's details, you need to provide the `ContactColumn#LinkedAccountValues` with the account type of the account you want to query while using the store. Here is an example of fetching a contact's WhatsApp details:

```kotlin
        contactStore.fetchContacts(
                predicate = ContactLookup(listOf(contactId)),
                columnsToFetch = listOf(
                    LinkedAccountValues("com.whatsapp")
                )
            ).collect { 
                  val contact = it.firstOrNull()
                  if (contact!=null){
                     // access the details using contact.linkedAccountValues
                  }
            }
```

The above sample asumes that the device owner has the WhatsApp app installed and logged in. If WhatsApp is not installed, then the emitted value will be empty.

Each account type can return a different number of items. WhatsApp, for example, currently returns 3 different items (one for calling the contact, one for video calling and one for opening the conversation with that contact).

## Launching linked account actions

When you hold a refence to a contact with its LinkedAccountValues queried, use the `mimetype` in order to use the one you need.

The following example launches the conversation of a contact on WhatsApp:

```kotlin
                    val linkedAccountValue = contact.linkedAccountValues.firstOrNull {
                        it.mimetype == "vnd.android.cursor.item/vnd.com.whatsapp.profile"
                    }
                    if (linkedAccountValue != null) {
                        val intent = Intent(
                            Intent.ACTION_VIEW, ContentUris.withAppendedId(
                                ContactsContract.Data.CONTENT_URI, linkedAccountValue.id
                            )
                        )
                        startActivity(intent)
                    }
```


## Common account types

| App name | Account Type | 
| --- | --- | 
| WhatsApp | `com.whatsapp` | 
| Telegram | `org.telegram.messenger` | 
| Signal | `org.thoughtcrime.securesms` | 
| Viber | `com.viber.voip` | 
| Kik | `kik.android` | 
| Duo | `com.google.android.apps.tachyon` | 
| Threema | `ch.threema.app` | 
