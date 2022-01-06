After you clone the repository locally, you will notice that the build will fail.

This is because one of the scripts used to push a new version to Maven requires some credentials to be present.

In order to fix this add the following to your `/local.properties` file.
```
sonatypeStagingProfileId=
ossrhUsername=
ossrhPassword=
signing.keyId=
signing.key=
signing.password=
```

and you are set. You can try running the sample app and everything should work. If not, [open a new issue](https://github.com/alexstyl/contactstore/issues/new)