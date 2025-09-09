# Building source code with Android Studio or command line:
To easily get started with RIA-DigiDoc-Android v3 project, check out [Building source code with Android Studio](Building-source-code-with-Android-Studio)

Modules can also be imported manually.

# Getting project modules
You can find the source code under [releases](https://github.com/open-eid/RIA-DigiDoc-Android/releases). Just download "Source code (zip or tar.gz)", unpack it and you're ready to go!

# Adding modules to your project
1. Download latest version of the source code if you haven't done so yet, and unpack it.
2. In Android Studio, choose File -> New -> Import Module...
3. Choose the directory where the unpacked source code is
4. Import modules as needed
5. After importing, build project 

# Fetch and package default configuration
Default configuration fetching and packaging is described in [config-lib](https://github.com/open-eid/RIA-DigiDoc-Android/wiki/config-lib)

# Libdigidocpp setup
You're almost done. In order for library to work with containers, it needs to prepare a few things first. For that you need to call setup method. We recommend you to do this at earliest opportunity. Setup will take some time, so you need to make sure it finishes first before starting any container actions.

If you have imported **libdigidoc-lib**, **crypto-lib** and **config-lib** modules, example setup libdigidocpp as follows:

```kotlin
   @Singleton
class LibrarySetup
    @Inject
    constructor(
        private val initialization: Initialization,
        private val cryptoInitialization: CryptoInitialization,
        private val configurationLoader: ConfigurationLoader,
        private val dataStore: DataStore,
    ) {
        private val logTag = "LibrarySetup"

        suspend fun setupLibraries(
            context: Context,
            isLoggingEnabled: Boolean,
        ) {
            cryptoInitialization.init(isLoggingEnabled)
            try {
                TSLUtil.setupTSLFiles(context)
                configurationLoader.initConfiguration(
                    context,
                    dataStore.getProxySetting(),
                    dataStore.getManualProxySettings(),
                )
            } catch (ex: Exception) {
                
            }

            try {
                initialization.init(context, isLoggingEnabled)
            } catch (e: Exception) {
                
            }
        }
    }
```
