# Summary

When you create a release, a docker image with the same tag name as the newly created git tag name (version of `mongodb-awesome-backup`) will be saved on Docker Hub.

# Procedure

1. create a Release
    * https://github.com/weseek/mongodb-awesome-backup/releases
    * Release description
        * Tags: <create a new one>
        * Notes: <refer bellow template>
            ```md
            * Supports
                * Some changes not related to application functionality. #PRID
            * Bug fixes
                * Some changes to the application bug fixes. #PRID
            * Improvements
                * Some changes to improve application functionality. #PRID
            * Features
                * Some changes to add functionality to the application. #PRID
            ```
