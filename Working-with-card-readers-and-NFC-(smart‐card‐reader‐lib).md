High level API for communicating with supported smart card readers in Android.

Currently supported smart card readers:

* [ACR38U PocketMate Smart Card Reader](https://www.acs.com.hk/en/products/228/acr38u-pocketmate-ii/)
* [ACR39U PocketMate II Smart Card Reader](https://www.acs.com.hk/en/products/425/acr39u-nf-pocketmate-ii-smart-card-reader-usb-type-c/)
* [SCR3500 B Smart Card Reader](https://www.identiv.com/products/smart-card-readers/contact/scr3500/)
* [SCR3500 C Smart Card Reader](https://www.identiv.com/products/smart-card-readers/contact/scr3500/)

#### Basic usage of Smart Card Reader

```kotlin
private val _idCardStatus = MutableLiveData(SmartCardReaderStatus.IDLE)
val idCardStatus: LiveData<SmartCardReaderStatus?> = _idCardStatus

init {
    CoroutineScope(Main).launch {
        smartCardReaderManager.status().asFlow().distinctUntilChanged().collect { status ->
            _idCardStatus.postValue(status)
        }
    }
}

val idCardStatus by idCardViewModel.idCardStatus.asFlow().collectAsState(SmartCardReaderStatus.IDLE)

// get the status of the smart card
// prompts the user for permissions and tries to connect to the card reader
// when reader is connected, tries to connect to the card in the reader
LaunchedEffect(idCardStatus) {
    idCardStatus?.let { status ->
        when (status) {
            SmartCardReaderStatus.IDLE -> {
                // no reader found
            }

            SmartCardReaderStatus.READER_DETECTED -> {
                // reader found, user should insert card into the reader
            }

            SmartCardReaderStatus.CARD_DETECTED -> {
                // card found in the reader, ready to communicate with the card
            }
        }
    } ?: run {}
}

smartCardReaderManager.connectedReader()
```

#### Checking NFC Status
```kotlin
private val _nfcStatus = MutableLiveData<NfcStatus?>(null)
val nfcStatus: LiveData<NfcStatus?> = _nfcStatus

suspend fun checkNFCStatus(nfcStatus: NfcStatus) {
    withContext(Main) {
        _nfcStatus.postValue(nfcStatus)
        when (nfcStatus) {
            NfcStatus.NFC_NOT_SUPPORTED -> // NFC not supported
            NfcStatus.NFC_NOT_ACTIVE -> // NFC turned off
            NfcStatus.NFC_ACTIVE -> // NFC active
        }
    }
}
```

#### Example usage with `id-card-lib` showing personal data from the connected card with NFCSmartCardReader
```kotlin
suspend fun loadPersonalData(
    activity: Activity,
    canNumber: String,
) {
    checkNFCStatus(
        nfcSmartCardReaderManager.startDiscovery(activity) { nfcReader, exc ->
            if ((nfcReader != null) && (exc == null)) {
                // NFC detected
                try {
                    val card = TokenWithPace.create(nfcReader)
                    card.tunnel(canNumber)

                    // NFC operations must run on the same thread as the startDiscovery callback.
                    // Only "runBlocking" works here — coroutines or new threads break the NFC session.
                    val data =
                        runBlocking {
                            idCardService.data(card)
                        }

                    _userData.postValue(data)
                } catch (e: Exception) {
                    // catch exceptions: TagLostException, ApduResponseException, PaceTunnelException, other technical errors
                } finally {
                    nfcSmartCardReaderManager.disableNfcReaderMode()
                }
            }
        },
    )
}
```

#### Example usage with `id-card-lib` showing personal data from the connected card with SmartCardReader

```kotlin
private val _userData = MutableLiveData<IdCardData?>(null)
val userData: LiveData<IdCardData?> = _userData

suspend fun loadPersonalData() =
    withContext(IO) {
        try {
            val token =
                withContext(IO) {
                    Token.create(smartCardReaderManager.connectedReader())
                }

            val data = idCardService.data(token)

            _userData.postValue(data)
        } catch (e: Exception) { }
    }

@Throws(Exception::class)
override suspend fun data(token: Token): IdCardData =
    withContext(Main) {
        val personalData = token.personalData()
        val authenticationCertificateData =
            token.certificate(CertificateType.AUTHENTICATION)
        val signingCertificateData = token.certificate(CertificateType.SIGNING)
        val pin1RetryCounter = token.codeRetryCounter(CodeType.PIN1)
        val pin2RetryCounter = token.codeRetryCounter(CodeType.PIN2)
        val pukRetryCounter = token.codeRetryCounter(CodeType.PUK)

        val authCertificate = ExtendedCertificate.create(authenticationCertificateData, certificateService)
        val signCertificate = ExtendedCertificate.create(signingCertificateData, certificateService)

        IdCardData(
            type = authCertificate.type,
            personalData = personalData,
            authCertificate = authCertificate,
            signCertificate = signCertificate,
            pin1RetryCount = pin1RetryCounter,
            pin2RetryCount = pin2RetryCounter,
            pukRetryCount = pukRetryCounter,
        )
    }
```