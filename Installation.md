1. We need to add the following maven repository to the project dependency repositories
    ```shell
      maven {
          url "https://raw.github.com/somia/ninchat-sdk-android/master"
      }
    ```
2. Then we need to add the following dependency to the project dependencies
    ```shell
    implementation 'com.ninchat:sdk:0.10.0'
    ```


*Current SDK Support Android **API level 23 or higher*** 

- [More about the API level and code name](https://source.android.com/setup/start/build-numbers)

<p align='right'>
  <a align="right" width=100 height=100 href="https://github.com/somia/ninchat-sdk-android/wiki/How-to-integrate-the-SDK"> Next </a>
</p>