## Checklist for publishing a new release

1. Change the version code and version name from `AndroidManifest.xml`
1. Update `CHANGELOG.md`
1. Update `whats_new_text` from `res/values/strings.xml` (both English and Finnish)
1. Tag the code: `git tag -a 2.0.x -m 'Tagged 2.0.x'; git push --tags`
1. Sign the app with Maven
1. Upload the file `target/testbedViewer.apk` to Google Play and activate it
1. Update "Recent Changes" in Google Play (both English and Finnish) 

##Testing checklist before release

1. Test that the application does not crash if it is killed by with the DDMS
