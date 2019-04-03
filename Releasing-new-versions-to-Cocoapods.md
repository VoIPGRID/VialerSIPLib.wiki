1. From develop branch run 
```
git pull
```
2. Create a release branch 
```
git checkout -b release/{version number}
```
3. Add the changes since the last release to `CHANGELOG.md`
4. Set the correct version number in `VialerSIPLib.podspec`
5. Add, commit and push these changes
6. Merge these changes into master and develop
8. Tag master branch with the release version 
```
git tag {version number} -m "{version number}"
```
9. Run the following commands to update github:

```
git push origin master
git push origin develop
git push origin --tags
git push origin :release/version-number
```
9. Run 
```
pod trunk push VialerSIPLib-iOS.podspec --use-libraries --allow-warnings
```
10. You can check if the update has been applied: https://cocoapods.org/pods/VialerSIPLib