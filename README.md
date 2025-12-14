## Steps to reproduce the problem

⚠️ Use at your own risk. ⚠️

* Run `./gradlew mkdmg` in the cloned repository.
* Edit `src/main/resources/dummy.txt`.
* Run `./gradlew mkdmg` again.

Then the content of directory `Applications` is deleted.
