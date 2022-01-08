I'm [Alex](https://www.twitter.com/alexstyl). I have used the ContactsProvider far too many times and it never gets easier to use. There are far too many caveats to get things right and it is not fun at all.

Because of this, I ended up making Contact Store, which is an alternative of the contacts API in Kotlin. It utilises Coroutine's Flow to notify the developer for updates happening to the Contacts database.

Contact Store is not meant to be a 1-to-1 mapping of the original Contacts API. You are not going to find a SQL-like syntax using this API. Instead, Contact Store is meant to make using Contacts in Android straightforward to use using a modern vocabulary and syntax.

The original Android Contacts API has been out there for 10 years or so without much update. It is powerful given that you have access to an SQL-like syntax. I am assuming that a lot of the features it provides were introduced because the platform developers were coding against the ContactProvider interface instead of supporting the features app developers would eventually end up using.

The project is constantly growing and is welcoming contributions. Have a look at [CONTRIBUTING.md](https://github.com/alexstyl/contactstore/blob/main/CONTRIBUTING.md) to learn more.

> If you are using the API and would like to share some nice words, [write in the project Guest Book](https://github.com/alexstyl/contactstore/issues/21)