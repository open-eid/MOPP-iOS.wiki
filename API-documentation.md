#### MoppLib / SkSigningLib API calls and types
* #### MoppLib
    * [_MoppLib Manager_](#mopplib_manager)
        * [setup](#manager_setup)
        * [moppLibVersion](#manager_mopplibversion)
        * [libdigidocppVersion](#manager_digidocversion)
    * [_Container Actions_](#container_actions)
        * [openContainer](#container_actions_open_container)
        * [createContainer](#container_actions_create_container)
        * [addDataFilesToContainer](#container_actions_add_file)
        * [removeDataFileFromContainer](#container_actions_remove_file)
        * [getContainers](#container_actions_getcontainers)
        * [removeSignature](#container_actions_removesignatures)
        * [saveDataFile](#container_actions_savedatafile)
        * [addSignature](#container_actions_addsignature)
    * [_Card Actions_](#card_actions)
        * [minimalCardPersonalData](#card_actions_minimaldata)
        * [cardPersonalData](#card_actions_personaldata)
        * [isReaderConnected](#card_actions_isreaderconnected)
        * [isCardInserted](#card_actions_iscardinserted)
        * [signingCertificate](#card_actions_signingcert)
        * [authenticationCertificate](#card_actions_authenticationcert)
        * [pin1RetryCount](#card_actions_pin1retrycount)
        * [pin2RetryCount](#card_actions_pin2retrycount)
        * [pukRetryCount](#card_actions_pukretrycount)
    * [_Pin Actions_](#pin_actions)
        * [changePuk](#pin_actions_changepuk)
        * [changePin1WithPin1](#pin_actions_changepin1withpin1)
        * [changePin1WithPuk](#pin_actions_changepin1withpuk)
        * [changePin2WithPin2](#pin_actions_changepin2withpin2)
        * [changePin2WithPuk](#pin_actions_changepin2withpuk)
        * [unblockPin1](#pin_actions_unlockpin1)
        * [unblockPin2](#pin_actions_unlockpin2)
    * [_Crypto Actions_](#crypto_actions)
        * [searchLdapData](#crypto_actions_searchldap)
        * [encryptData](#crypto_actions_encryptdata)
        * [decryptData](#crypto_actions_decryptdata)
        * [parseCdocInfo](#crypto_actions_parsecdoc)
    * [_Smart-card Readers Manager_](#readers_manager)
        * [startDiscoveringReaders](#readers_manager_start)
        * [stopDiscoveringReaders](#readers_manager_stop)
        * [setDelegate](#readers_manager_set_delegate)
        * [MoppLibCardReaderManagerDelegate protocol](#readers_manager_delegate)
        * [MoppLibCardReaderStatus enum](#readers_manager_reader_status)
  * [_Constants and types_](#constants)
    * [MoppLibSignatureStatus enum](#constants_signature_status)
    * [MoppLibErrorCode enum](#constants_errorcode)
    * [Notifications](#constants_notifications)
    * [Block type definitions](#constants_blocks)
  * [_Response objects_](#response_objects)
    * [MoppLibCertificateData](#response_object_certdata)
    * [MoppLibPersonalData](#response_object_personaldata)
    * [MoppLibContainer](#response_object_container)
    * [MoppLibDataFile](#response_object_datafile)
    * [MoppLibSignature](#response_object_signature)
    * [MoppLibMobileCreateSignatureResponse](#response_object_mobilecreatesignatureresponse)
    * [CdocInfo](#response_object_cdocinfo)
    * [Addressee](#response_object_addressee)
    * [CryptoDataFile](#response_object_cryptodatafile)
    * [MoppLdapConfiguration](#response_object_moppldapconfiguration)
    * [MoppLibConfiguration](#response_object_mopplibconfiguration)

#### SkSigningLib

##### Mobile-ID
* [Mobile-ID service](#mobile_id)
    *  [RequestSignature](#mobileid_requestsignature)
        * [getCertificate](#mobileid_getcertificate)
    *  [Session](#mobileid_session)
        * [getSession](#mobileid_getsession)
        * [getSessionStatus](#mobileid_getsessionstatus)
    * [Validate signature](#mobileid_validatesignature) (****MoppLib****)
        * [isSignatureValid](#mobileid_issignaturevalid)
  

##### Smart-ID
* [Smart-ID service](#smart_id)
    *    [getCertificate](#smartid_getcertificate)
        *  [getSignature](#smartid_getsignature)
        *  [getSessionStatus](#smartid_getsessionstatus)
    * [Validate signature](#smartid_validatesignature) (****MoppLib****)
        *  [isSignatureValid](#smartid_issignaturevalid)

*  [Constants and types](#sksigninglib_constants)
    * [Block type definitions](#sksigninglib_constants_blocks)
*  [Request objects](#sksigninglib_request_objects)
    * [CertificateRequestParameters](#certificate_request_parameters)
    * [SessionRequestParameters](#session_request_parameters)
    *  [enum PollingProcess](#pollingprocess_request)
    * [SessionStatusRequestParameters](#certificate_request_parameters)
    *  [SIDCertificateRequestParameters](#sid_certificate_request_parameters)
    *  [SIDSignatureRequestParameters](#sid_signature_request_parameters)
    *  [SIDSignatureRequestParametersProperties](#sid_signature_request_parameters_properties)
*  [Response objects](#sksigninglib_response_objects)
    *  [CertificateResponse](#certificate_response_parameters)
    *  [SessionResponse](#session_response_parameters)
    *  [SessionStatusResponse](#sessionstatus_response_parameters)
    *  [SessionResponseSignature](#session_response_signature_parameters)
    * [SIDSessionResponse](#sid_session_response)
    * [SIDSessionStatusResponse](#sid_session_status_response)
    * [SIDSessionStatusResponseResult](#sid_session_status_response_result)
    * [SIDSessionStatusResponseSignature](#sid_session_status_response_signature)
    * [SIDSessionStatusResponseCertificate](#sid_session_status_response_certificate)
    * [enum SigningError](#constants_errorcode)
    

<br><a name="mopplib_manager"></a></br>
### <span style="color:#006EB5">_MoppLib Manager_</span>
First-time setup and version info



<br><a name="manager_setup"></a></br>
## setup

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (void)setupWithSuccess:(VoidBlock)success andFailure:(FailureBlock)failure usingTestDigiDocService:(BOOL)useTestDDS andTSUrl:(NSString *)tsUrl withMoppConfiguration:(MoppLibConfiguration *)moppConfiguration;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```EmptySuccessBlock```](#constants_blocks) | Called by the ```setupWithSuccess``` when setup is completed successfully
| failure | [```FailureBlock```](#constants_blocks) | Called when something goes wrong with the setup
| useTestDDS | ```BOOL``` | Set to ```YES``` when need to use Digidoc Test Service
| andTSUrl | ```NSString``` | TS URL to use with Digidoc Service
| moppConfiguration | ```MoppLibConfiguration``` | Central configuration to get data from
#### Return value
None
#### Remarks
Preliminary setup for MoppLib. Digidocpp is configured and initialized. TLS certificates cache is updated.
> This method should be called before any other API call



<br><a name="manager_mopplibversion"></a></br>
## moppLibVersion

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (NSString *)moppLibVersion;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```NSString*``` | Textual representation of MoppLib version
#### Remarks
This method returns textual representation of MoppLib version



<br><a name="manager_digidocversion"></a></br>
<a name="manager_digidocversion"/>
## libdigidocppVersion

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (NSString *)libdigidocppVersion;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```NSString*``` | Textual representation of libdigidocpp version
#### Remarks
This method returns textual representation of libdigidocpp version

<br><a name="container_actions"></a></br>
### <span style="color:#006EB5">_Container Actions_</span>
Signed container actions:
* creating container
* validating container
* removing and adding signature to and from container
* adding and removing data files to and from container
* extracting data files from container



<br><a name="container_actions_open_container"></a></br>
## openContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)openContainerWithPath:(NSString *)containerPath success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container file
| success | [```ContainerBlock```](#constants_blocks) | Called when container is successfully validated; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when invalidating container fails; has ```NSError*``` object as parameter for additional information
#### Return value
None
#### Remarks
This method is used to validate container. If container is successfully validated then ```MoppLibContainer``` object is returned
as ```ContainerBlock``` parameter



<br><a name="container_actions_create_container"></a></br>
## createContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)createContainerWithPath:(NSString *)containerPath withDataFilePaths:(NSArray *)dataFilePaths success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path for new container
| dataFilePaths | ```NSArray*``` | Array of strings containing file paths to data files for including to created container
| success | [```ContainerBlock```](#constants_blocks) | Called when container is successfully created; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when creating new container fails; has ```NSError*``` object as parameter for additional information
#### Return value
None
#### Remarks
This method creates a new container and validates it. ```MoppLibContainer``` object is returned from ContainerBlock if operations is successful



<br><a name="container_actions_add_file"></a></br>
## addDataFilesToContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)addDataFilesToContainerWithPath:(NSString *)containerPath withDataFilePaths:(NSArray *)dataFilePaths success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Existing file path to container
| dataFilePaths | ```NSArray*``` | Array of data file paths to add to container
| success | [```ContainerBlock```](#constants_blocks) | Called when data files are successfully added to container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when adding data files to container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method adds files to container



<br><a name="container_actions_remove_file"></a></br>
## removeDataFileFromContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objective-c
- (void)removeDataFileFromContainerWithPath:(NSString *)containerPath atIndex:(NSUInteger)dataFileIndex success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Path to existing container file
| dataFileIndex | ```NSUInteger``` | Index to data file to remove from container
| success | [```ContainerBlock```](#constants_blocks) | Called when data file is successfully removed from container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when removing data file from container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method removes data file from container



<br><a name="container_actions_getcontainers"></a></br>
## getContainers

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objective-c
- (void)getContainersWithSuccess:(void(^)(NSArray *containers))success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | ```void(^)(NSArray *containers)``` | Called when data file is successfully removed from container; has array of ```MoppLibContainer``` type objects as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving available containers fail; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method receives all available containers



<br><a name="container_actions_removesignatures"></a></br>
## removeSignature

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)removeSignature:(MoppLibSignature *)moppSignature fromContainerWithPath:(NSString *)containerPath success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| moppSignature | [```MoppLibSignature ```](#response_object_signature) | Signature to remove from container
| containerPath | ```NSString*``` | Path to existing container file
| success | [```ContainerBlock```](#constants_blocks) | Called when signature is successfully removed from container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when removing signature from container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method removes signature from container



<br><a name="container_actions_savedatafile"></a></br>
## saveDataFile

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)container:(NSString *)containerPath saveDataFile:(NSString *)fileName to:(NSString *)path success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Path to existing container file
| filename | ```NSString*``` | File name to save data file as
| path | ```NSString*``` | Folder path to save data file to
| success | ```VoidBlock``` | Called when data file is successfully extracted from container and saved to specified location
| failure | [```FailureBlock```](#constants_blocks) | Called when extracting data file from container fails to saving data file to specified location fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method extracts data file from the container and saves it to the specified location



<br><a name="container_actions_addsignature"></a></br>
## addSignature
MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)addSignature:(NSString *)containerPath withPin2:(NSString*)pin2 success:(void(^)(MoppLibContainer *container, BOOL signatureWasAdded))success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container
| pin2 | ```NSString*``` | PIN2 code
| success | ```void(^)(MoppLibContainer *container, BOOL signatureWasAdded)``` | Returns ```MoppLibContainer``` as a parameter; signatureWasAdded indicates whether signature was added
| failure | [```FailureBlock```](#constants_blocks) | Called when adding signature to container fails;
#### Return value
None
#### Remarks
This method adds a signature to the container



<br><a name="card_actions"></a></br>
### <span style="color:#006EB5">Card Actions</span>
ID-card actions


<br><a name="card_actions_minimaldata"></a></br>
## minimalCardPersonalData
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)minimalCardPersonalDataWithSuccess:(PersonalDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```PersonalDataBlock```](#constants_blocks) | Called when minimal card personal data is received successfully
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving minimal card personal data fails
#### Return value
None
#### Remarks
This method receives minimal card personal data



<br><a name="card_actions_personaldata"></a></br>
## cardPersonalData
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)cardPersonalDataWithSuccess:(PersonalDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```PersonalDataBlock```](#constants_blocks) | Called when receiving card personal data succeeds
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving card personal data fails
#### Return value
None
#### Remarks
This method receives card personal data



<br><a name="card_actions_isreaderconnected"></a></br>
## isReaderConnected
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (BOOL)isReaderConnected;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```BOOL``` | ```YES``` if reader connected, ```NO ``` otherwise
#### Remarks
This method checks if reader is connected



<br><a name="card_actions_iscardinserted"></a></br>
## isCardInserted
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)isCardInserted:(BoolBlock) completion;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| completion | [```BoolBlock```](#constants_blocks) | ```YES``` if card is inserted, ```NO ``` otherwise
#### Return value
None
#### Remarks
This method checks if card is inserted into the reader

<br><a name="card_actions_signingcert"></a></br>
## signingCertificate
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)signingCertificateWithSuccess:(CertDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```CertDataBlock```](#constants_blocks) | Called when information about signing certificate is successfully received
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving information about signing certificate fails
#### Return value
None
#### Remarks
This method provides information about signing certificate



<br><a name="card_actions_authenticationcert"></a></br>
## authenticationCertificate
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)authenticationCertificateWithSuccess:(CertDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```CertDataBlock```](#constants_blocks) | Called when information about authentication certificate is successfully received
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving information about authentication certificate fails
#### Return value
None
#### Remarks
This method provides information about authentication certificate



<br><a name="card_actions_pin1retrycount"></a></br>
## pin1RetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pin1RetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PIN1 retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PIN1 retry count
#### Return value
None
#### Remarks
This method provides number of PIN1 attempts left before PIN1 is blocked.


<br><a name="card_actions_pin2retrycount"></a></br>
## pin2RetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pin1RetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PIN2 retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PIN2 retry count
#### Return value
None
#### Remarks
This method provides number of PIN2 attempts left before PIN2 is blocked.



<br><a name="card_actions_pukretrycount"></a></br>
## pukRetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pukRetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PUK retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PUK retry count
#### Return value
None
#### Remarks
This method provides number of PUK attempts left before PUK is blocked.



<br><a name="pin_actions"></a></br>
### <span style="color:#006EB5">Pin Actions</span>

<br><a name="pin_actions_changepuk"></a></br>
## changePuk
MoppLinPinActions.h, @interface MoppLinPinActions
#### Syntax
```objectivec
+ (void)changePukTo:(NSString *)newPuk withOldPuk:(NSString *)oldPuk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPuk | ```NSString*``` | New PUK code
| oldPuk | ```NSString*``` | Current PUK code
| success | [```VoidBlock```](#constants_blocks) | Called when PUK is successfully changed to a new one
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PUK code
#### Return value
None
#### Remarks
This method changes PUK code from old to new one



<br><a name="pin_actions_changepin1withpin1"></a></br>
## changePin1WithPin1
MoppLinPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin1To:(NSString *)newPin1 withOldPin1:(NSString *)oldPin1 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| oldPin1 | ```NSString*``` | Old PIN1 code
| success | [```VoidBlock```](#constants_blocks) | Called when PIN1 is changed successfully using PIN1
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PIN1 code
#### Return value
None
#### Remarks
This method changes PIN1 code using old PIN1



<br><a name="pin_actions_changepin1withpuk"></a></br>
## changePin1WithPuk
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin1To:(NSString *)newPin1 withPuk:(NSString *)puk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| puk | ```NSString*``` | PUK code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN1 is successfully changed with PUK code
| failure | [```FailureBlock```](#constants_blocks) | Called something went wrong changing PIN1 with PUK code
#### Return value
None
#### Remarks
This method changes PIN1 code using PUK code



<br><a name="pin_actions_changepin2withpin2"></a></br>
## changePin2WithPin2
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin2To:(NSString *)newPin2 withOldPin2:(NSString *)oldPin2 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin2 | ```NSString*``` | New PIN2 code
| oldPin2 | ```NSString*``` | Old PIN2 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 is successfully changed with PIN2 code
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PIN2 code
#### Return value
None
#### Remarks
This method changes PIN2 code using old PIN2



<br><a name="pin_actions_changepin2withpuk"></a></br>
## changePin2WithPuk
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin2To:(NSString *)newPin2 withPuk:(NSString *)puk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| puk | ```NSString*``` | PUK code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 is successfully changed
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN2 changing failed
#### Return value
None
#### Remarks
This method changes PIN2 code using PUK code



<br><a name="pin_actions_unlockpin1"></a></br>
## unblockPin1
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)unblockPin1WithPuk:(NSString *)puk newPin1:(NSString *)newPin1 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| puk | ```NSString*``` | PUK code
| newPin1 | ```NSString*``` | new PIN1 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN1 code successfully unblocked
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN1 code unblocking fails
#### Return value
None
#### Remarks
This method unblocks PIN1 using PUK code



<br><a name="pin_actions_unlockpin2"></a></br>
## unblockPin2
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)unblockPin2WithPuk:(NSString *)puk newPin2:(NSString *)newPin2 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| puk | ```NSString*``` | PUK code
| newPin2 | ```NSString*``` | New PIN2 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 code successfully unblocked
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN2 code unblocking fails
#### Return value
None
#### Remarks
This method unblocks PIN2 code using PUK

<br><a name="crypto_actions"></a></br>
### <span style="color:#006EB5">Crypto Actions</span>

<br><a name="crypto_actions_searchldap"></a></br>
## searchLdapData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)searchLdapData:(NSString *)identifier success:(LdapBlock)success failure:(FailureBlock)failure configuration:(MoppLdapConfiguration *)moppLdapConfiguration;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| identifier | ```NSString*``` | LDAP search request identifier
| success | ```LdapBlock``` | Called on successful completion of action.
| failure | ```FailureBlock``` | Block to be called when action fails. Includes error
| moppLdapConfiguration | ```MoppLdapConfiguration``` | LDAP configuration from central configuration
#### Return value
None
#### Remarks
This method is used to search ldap data

<br><a name="crypto_actions_encryptdata"></a></br>
## encryptData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)encryptData:(NSString *)fullPath withDataFiles:(NSArray*)dataFiles withAddressees:(NSArray*)addressees success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of encrypted file
| dataFiles | ```NSArray*``` | Array of ```CryptoDataFile``` associated with data files to be encrypted
| addressees | ```NSArray*``` | Array of ```Addressee``` associated with addressees of the encrypted file
| success | ```VoidBlock``` | Called when file is encrypted successfully
| failure | ```FailureBlock``` | Called when something went wrong with encryption
#### Return value
None
#### Remarks
This method is used to encrypt data

<br><a name="crypto_actions_decryptdata"></a></br>
## decryptData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)decryptData:(NSString *)fullPath withPin1:(NSString*)pin1 success:(DecryptedDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of encrypted file
| pin1 | ```NSString*``` | PIN1 code
| success | ```DecryptedDataBlock``` | Called when file is decrypted successfully
| failure | ```FailureBlock``` | Called when something went wrong with decryption
#### Return value
None
#### Remarks
This method is used to decrypt CDOC

<br><a name="crypto_actions_parsecdoc"></a></br>
## parseCdocInfo
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)parseCdocInfo:(NSString *)fullPath success:(CdocContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of CDOC container
| success | ```CdocContainerBlock``` | Called when file is parsed successfully
| failure | ```FailureBlock``` | Called when something went wrong with parsing
#### Return value
None
#### Remarks
This method is used to parse and get info of CDOC container

<br><a name="mobile_id"></a></br>
### <span style="color:#006EB5">Mobile-ID Service</span>

<br><a name="mobile_id_create_signature"></a></br>
## mobileCreateSignatureWithContainer
MoppLibService.h, @interface MoppLibService
#### Syntax
```objectivec
- (void)mobileCreateSignatureWithContainer:(NSString *)containerPath idCode:(NSString *)idCode language:(NSString *)language phoneNumber:(NSString *)phoneNumber withCompletion:(MobileCreateSignatureResponseBlock)completion andStatus:(SignatureStatusBlock)signatureStatus;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container
| idCode | ```NSString*``` | Personal identification code
| language | ```NSString*``` | ISO language code
| phoneNumber | ```NSString*``` | Phone number with country code
| completion | [```MobileCreateSignatureResponseBlock```](#constants_blocks) | Called when container successfully signed using Mobile-ID
| status | [```SignatureStatusBlock```](#constants_blocks) | Status code returned in Mobile-ID signing process;
#### Return value
None
#### Remarks
This is method is used to sign a container using Mobile-ID signing.
Language parameter indicates in which language Mobile-ID challenge dialog in the phone is displayed.


<br><a name="mobile_id_cancel_polling"></a></br>
## cancelMobileSignatureStatusPolling
MoppLibService.h, @interface MoppLibService
#### Syntax
```objectivec
- (void)cancelMobileSignatureStatusPolling;
```
#### Parameters
None
#### Return value
None
#### Remarks
This method cancels Mobile-ID signing process


<br><a name="readers_manager"></a></br>
### <span style="color:#006EB5">Smart-card readers manager</span>

<br><a name="readers_manager_start"></a></br>
## startDiscoveringReaders
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)startDiscoveringReaders;
```
#### Parameters
None
#### Return value
None
#### Remarks
Starts supported smart-card readers discovery.
```MoppLibCardReaderManagerDelegate ``` can be used for discovered reader
status change


<br><a name="readers_manager_stop"></a></br>
## stopDiscoveringReaders
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)stopDiscoveringReaders;
```
#### Parameters
None
#### Return value
None
#### Remarks
Prevents supported smart-card readers discovery when called


<br><a name="readers_manager_set_delegate"></a></br>
## setDelegate
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)setDelegate:id<MoppLibCardReaderManagerDelegate> delegate;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| delegate | ```MoppLibCardReaderManagerDelegate ``` | Protocol to propagate card reader status change events
#### Return value
None
#### Remarks
Set's status change delegate for ```MoppLibCardReaderManager```



<br><a name="readers_manager_delegate"></a></br>
## MopplibCardReaderManagerDelegate protocol
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
@protocol MoppLibCardReaderManagerDelegate
```
#### Methods
- (void)moppLibCardReaderStatusDidChange:(MoppLibCardReaderStatus)status;
#### Remarks
Used to delegate card reader status to the protocol implementation.



<br><a name="readers_manager_reader_status"></a></br>
## MoppLibCardReaderStatus enum
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
@protocol MoppLibCardReaderManagerDelegate
```
#### Values
| Name | Value | Description
| ------ | ------ | ----
| ReaderNotConnected | 0 | Supported reader is discovered
| ReaderConnected | 1 | Reader is discovered and connection to it has been made
| CardConnected | 2 | Card is inserted into the reader and powered on
#### Remarks
Smart-card reader status returned from MopplibCardReaderManagerDelegate's moppLibCardReaderStatusDidChange


<br><a name="constants"></a></br>
### <span style="color:#006EB5">Constants and types</span>

<br><a name="constants_signature_status"></a></br>
## enum MoppLibSignatureStatus
MoppLibConstants.h
#### Syntax
```objectivec
typedef NS_ENUM(int, MoppLibSignatureStatus)
```
#### Parameters
| Name | Value | Description
| ------ | ------ | ----
| Valid | 0 | Signature is valid and equal to a handwritten signature
| Warning | 1 | Signature is valid but has warnings. Container has a specific feature that usually has arisen accidentally when containers were created.
| NonQSCD | 2 | The signature is not created by a QSCD
| Invalid | 3 | Digital signature has been declared invalid
| UnknownStatus | 4 | Program was unable to check the validity of the signature at the given moment.


<br><a name="constants_errorcode"></a></br>
## enum MoppLibErrorCode
MoppLibConstants.h
#### Syntax
```objectivec
typedef NS_ENUM(NSUInteger, MoppLibErrorCode)
```
#### Entries
| Name | Value | Description
| ------ | ------ | ----
| moppLibErrorReaderNotFound | 10001 | Reader is not connected to phone
| moppLibErrorCardNotFound | 10002 | Reader is connected, but card is not detected
| moppLibErrorCardVersionUnknown | 10003 | Unknown card version
| moppLibErrorWrongPin | 10004 | Provided pin is wrong
| moppLibErrorGeneral | 10005 | General error
| moppLibErrorInvalidPin | 10006 | New pin does not apply to rules
| moppLibErrorPinMatchesVerificationCode | 10007 | New pin must be different from old pin or puk
| moppLibErrorIncorrectPinLength | 10008 | New pin is too short or too long
| moppLibErrorPinTooEasy | 10009 | New pin is too easy
| moppLibErrorPinContainsInvalidCharacters | 10010 | Pin contains invalid characters. Only numbers are allowed
| moppLibErrorUrlSessionCanceled | 10012 | NSURLErrorCanceled occurred when connecting to external service.
| moppLibErrorXmlParsingError | 10013 | AEXMLDocument loadXml failed to parse data to XML.
| MoppLibErrorDDSError | 10014 | DigiDoc Service error
| moppLibErrorPinNotProvided | 10015 | User did not provide pin for action that required authentication
| moppLibErrorPinBlocked | 10016 | User did not provide pin for action that required authentication
| moppLibErrorFileNameTooLong | 10017 | File name too long
| moppLibErrorNoInternetConnection | 10018 | No internet connection
| moppLibErrorPinMatchesOldCode | 10019 | New pin must be different from old pin or puk
| moppLibErrorReaderSelectionCanceled | 10020 | User canceled card reader selection
| moppLibErrorRestrictedApi | 10021 | Restricted API. Some functionality is not available for third-party apps
| moppLibErrorLdapResponseNotFound | 10022 | Empty Ldap response
| moppLibErrorDuplicatedFilename | 10023 | Filename already exists in container

<br><a name="constants_notifications"></a></br>
## Notifications
MoppLibConstants.h
#### Notifications names
| Name | Description
| ---- | ----
| kMoppLibNotificationReaderStatusChanged | Notification to indicate reader status change
| kMoppLibNotificationRetryCounterChanged | Notification to indicate retry counter change


<br><a name="constants_blocks"></a></br>
## Block type definitions
MoppLibConstants.h

| Name | Type | Description
| ------ | ------ | ----
| DataSuccessBlock | ```void (^)(NSData *responseData);``` | NSData* type object returned on successful operation
| ObjectSuccessBlock | ```void (^)(NSObject *responseObject);``` | NSObject* type object returned on successful operation
| FailureBlock | ```void (^)(NSError *error);``` | NSError* type object return upon operation failure
| CertDataBlock | ```void (^)(MoppLibCertificateData *certData);``` | MoppLibCertificateData* type object returned on successful operation
| PersonalDataBlock | ```void (^)(MoppLibPersonalData *personalData);``` | MoppLibPersonalData* type object returned on successful operation
| SignatureStatusBlock | ```void (^) (MoppLibContainer *container, NSError *error, NSString *status);``` | Block used for signature status information
| ContainerBlock | ```void (^)(MoppLibContainer *container);``` | MoppLibContainer* type object returned on successful container operation
| LdapBlock | ```void (^)(NSMutableArray *ldapResponse);```| NSMutableArray* of  ```Addressee``` objects returned on successful operation
| CdocContainerBlock | ```void (^)(CdocInfo *cdocInfo);```| CdocInfo* type object returned on successful operation
| DecryptedDataBlock | ```void (^)(NSMutableDictionary *decryptedData);```| NSMutableDictionary* type object returned on successful operation
| MobileCreateSignatureResponseBlock | ```void (^)(MoppLibMobileCreateSignatureResponse);``` | Mobile-ID signature response object return on successful Mobile-ID sign operation
| BoolBlock | ```void (^)(BOOL);``` | Block type with ```BOOL``` as a parameter
| NumberBlock | ```void (^)(NSNumber*)``` | Block type with ```NSNumber*``` as a parameter
| VoidBlock | ```void (^)(void);``` | Empty callback block


<br><a name="response_objects"></a></br>
### <span style="color:#006EB5">Response objects</span>
Objects returned from various MoppLib operations

<br><a name="response_object_certdata"></a></br>
## MoppLibCertificateData
MoppLibCertificateData.h, @interface MoppLibCertificateData
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| isValid | ```BOOL``` | ```YES``` if certificate is valid, ```NO ``` otherwise
| expiryDate | ```NSDate*``` | Expiry date of certificate
| organization | ```MoppLibCertOrganization``` | Organization of certificate
#### MoppLibCertOrganization enum
| Name | Value | Description
| ---- | ----- | ----
| IDCard | 0 | ID-card
| MobileID | 1 |  Mobile-ID
| DigiID | 2 | Digi-ID
| EResident | 3 | E-resident
| Unknown | 4 | Unknown

<br><a name="response_object_personaldata"></a></br>
## MoppLibPersonalData
MoppLibPersonalData.h, @interface MoppLibPersonalData
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| firstNameLine1 | ```NSString*``` | Person's given name
| firstNameLine2 | ```NSString*``` | Person's given name
| surname | ```NSString*``` | Person's surname
| sex | ```NSString*``` |  Person's sex
| nationality | ```NSString*``` | Person's nationality
| birthDate | ```NSString*``` | Person's birth date
| personalIdentificationCode | ```NSString*``` |  Personal identification code
| documentNumber | ```NSString*``` | Document number
| expiryDate | ```NSString*``` |  Expiration date
| dateIssued | ```NSString*``` | Date issued
| residentPermitType | ```NSString*``` | Type of residence permit


<br><a name="response_object_container"></a></br>
## MoppLibContainer
MoppLibContainer.h, @interface MoppLibContainer
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| fileName | ```NSString*``` | Name of the container
| filePath | ```NSString*``` | File path of the container
| fileAttributes | ```NSDictionary*``` | File attributes of the container
| dataFiles | ```NSArray*``` | Array of ```MoppLibDataFile ``` objects associated with the container
| signatures | ```NSArray*``` | Array of ```MoppLibSignature ``` objects associated with the container
#### Member methods
| Name | Return value | Description
| ---- | ------------ | ---
| isSigned | ```BOOL``` | Returns ```YES``` if container is signed, ```NO ``` otherwise
| isEmpty | ```BOOL``` | Returns ```YES``` if container has no signatures of data files, ```NO ``` otherwise
| isDDocType | ```BOOL``` | Returns ```YES``` container is DDOC type, ```NO ``` otherwise
| isAsiceType | ```BOOL``` | Returns ```YES``` if container is ASiC-E type, ```NO ``` otherwise
| isLegacyType | ```BOOL``` | Return ```YES``` if container is legacy type (ADOC, EDOC, DDOC, ASICS, PDF), ```NO ``` otherwise
| fileNameWithoutExtension | ```NSString*``` | Container name without the extension
| getNextSignatureId | ```NSString*``` | Returns next signature ID

<br><a name="response_object_datafile"></a></br>
## MoppLibDataFile
MoppLibDataFile.h, @interface MoppLibDataFile
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| mediaType | ```NSString*``` | Media type of the data file
| fieldId | ```NSString*``` | File ID of the data file
| fileName | ```NSString*``` | Filename of data file
| fileSize | ```long``` | File size of data file

<br><a name="response_object_signature"></a></br>
## MoppLibSignature
MoppLibSignature.h, @interface MoppLibSignature
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| subjectName | ```NSString*``` | Contains signer's full name and personal identification code
| timestamp | ```NSDate*``` | Signature timestamp
| status | ```MoppLibSignatureStatus``` | Signature status

<br><a name="response_object_mobilecreatesignatureresponse"></a></br>
## MoppLibMobileCreateSignatureResponse
MoppLibMobileCreateSignatureResponse.h, @interface MoppLibMobileCreateSignatureResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| challengeId | ```NSString*``` | Mobile-ID challenge ID
| sessCode | ```NSInteger``` | Session code
| status | ```NSString*``` | Signature response status

<br><a name="response_object_cdocinfo"></a></br>
## CdocInfo
CdocInfo.h, @interface CdocInfo
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| addressees | ```NSMutableArray<Addressee *>``` | Cdoc container addressees
| dataFiles | ```NSMutableArray<CryptoDataFile *>``` | Cdoc container data files

<br><a name="response_object_addressee"></a></br>
## Addressee
Addressee.h, @interface Addressee
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| givenName | ```NSString*``` | Given name of addressee
| surname | ```NSString*``` | Surname of addressee
| identifier | ```NSString*``` | Identifier of addressee
| type | ```NSString*``` | Type of addressee certificate
| cert | ```NSData*``` | Auth certificate of addressee
| validTo | ```NSDate*``` | Expiration date of addressee auth certificate

<br><a name="response_object_cryptodatafile"></a></br>
## CryptoDataFile
CryptoDataFile.h, @interface CryptoDataFile
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| filename | ```NSString*``` | Filename of data file
| filePath | ```NSString*``` | File path of data file

<br><a name="response_object_moppldapconfiguration"></a></br>
## MoppLdapConfiguration
MoppLdapConfiguration.h, @interface MoppLdapConfiguration
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| LDAPPERSONURL | ```NSString*``` | LDAP URL to search persons
| LDAPCORPURL | ```NSString*``` | LDAP URL to search corporations

<br><a name="response_object_mopplibconfiguration"></a></br>
## MoppLibConfiguration
MoppLibConfiguration.h, @interface MoppLibConfiguration
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| SIVAURL | ```NSString*``` | SiVa (Signature Verification) URL
| TSLURL | ```NSString*``` | TSL (Trust Service Status List) URL
| TSLCERTS | ```NSArray*``` | Array of ```NSString``` associated with TSL certificates (PEM or DER format)
| TSAURL | ```NSString*``` | TSA (Time Stamping Authority) URL
| OCSPISSUERS | ```NSDictionary*``` | Dictionary of ```NSString``` :  ```NSString``` associated with OCSP (Online Certificate Status Protocol) issuers


<br><a name="mobile_id"></a></br>
### <span style="color:#006EB5">Mobile-ID</span>

Mobile-ID service now uses the [Mobile-ID REST API](https://github.com/SK-EID/MID) and has been moved to "**SkSigningLib**" package. The package is written in **Swift** programming language. The following examples are in Swift language.

<br><a name="mobileid_requestsignature"></a></br>
## RequestSignature
Requests signature for Mobile-ID

<br><a name="mobileid_getcertificate"></a></br>
### getCertificate
RequestSignature.swift, protocol CertificateRequest
#### Syntax
```swift
func getCertificate(baseUrl: String, requestParameters: CertificateRequestParameters, trustedCertificates: [String]?, completionHandler: @escaping (Result<CertificateResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Mobile-ID. Path "/certificate" will be added to the base URL.
| requestParameters | [```CertificateRequestParameters```](#sksigninglib_constants_blocks) | Parameters that are sent to the service.
| completionHandler | [```Result<CertificateResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to get certificate for signing with Mobile-ID.

<br><a name="mobileid_session"></a></br>
## Session
Gets the session ID and polls session status

<br><a name="mobileid_getsession"></a></br>
### getSession
Session.swift, protocol SessionRequest
#### Syntax
```swift
func getSession(baseUrl: String, requestParameters: SessionRequestParameters, trustedCertificates: [String]?, completionHandler: @escaping (Result<SessionResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Mobile-ID. Path "/signature" will be added to the base URL.
| requestParameters | [```SessionRequestParameters```](#sksigninglib_constants_blocks) | Parameters that are sent to the service.
| completionHandler | [```Result<SessionResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to get session ID for signing with Mobile-ID. Session ID is used to poll session status.

<br><a name="mobileid_getsessionstatus"></a></br>
### getSessionStatus
Session.swift, protocol SessionRequest
#### Syntax
```swift
func getSessionStatus(baseUrl: String, process: PollingProcess, requestParameters: SessionStatusRequestParameters, trustedCertificates: [String]?, completionHandler: @escaping (Result<SessionStatusResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Mobile-ID. Path "/signature/session/{sessionId}?timeoutMs={timeoutMs}" will be added to the base URL. Values are taken from requestParameters.
| process | [```PollingProcess```](#sksigninglib_constants_blocks) | Determines if session is for authentication or signing.
| requestParameters | [```SessionRequestParameters```](#sksigninglib_constants_blocks) | Parameters that are used in URL.
| completionHandler | [```Result<SessionStatusResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to poll as long as Mobile-ID signing service responds.

<br><a name="mobileid_validatesignature"></a></br>
## Validate signature (MoppLib)
Validate signature after successful Mobile-ID response. **MoppLib** framework must be used.

<br><a name="mobileid_issignaturevalid"></a></br>
### isSignatureValid
MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
+ (void)isSignatureValid:(NSString *)cert signatureValue:(NSString *)signatureValue success:(BoolBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ---- |
| cert | ```NSString*``` | Certificate in base64 format
| signatureValue | ```NSString*``` | Signature value from Mobile-ID successful response
| success | [```BoolBlock```](#constants_blocks) | ```YES``` if validation is successful, ```NO ``` otherwise
| failure | [```FailureBlock```](#constants_blocks) | Called when validating signature fails
#### Return value
None
#### Remarks
This method validates Mobile-ID signature



<br><a name="smart_id"></a></br>
### <span style="color:#006EB5">Smart-ID</span>

Smart-ID service uses the [Smart-ID REST API](https://github.com/SK-EID/smart-id-documentation) and has been implemented in "**SkSigningLib**" package. The package is written in **Swift** programming language. The following examples are in Swift language.

<br><a name="smartid_getcertificate"></a></br>
## getCertificate
Requests certificate for Smart-ID

SIDRequest.swift, protocol SIDRequestProtocol
#### Syntax
```swift
func getCertificate(baseUrl: String, country: String, nationalIdentityNumber: String, requestParameters: SIDCertificateRequestParameters, trustedCertificates: [String]?, completionHandler: @escaping (Result<SIDSessionResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Smart-ID. Path "/certificate/pno/{country}/{nationalIdentityNumber}" will be added to the base URL.
| country | ```String``` | User country
| nationalIdentityNumber | ```String``` | User personal code
| requestParameters | [```SIDCertificateRequestParameters```](#sksigninglib_constants_blocks) | Parameters that are sent to the service.
| trustedCertificates | ```[String]?``` | Certificates to trust
| completionHandler | [```Result<SIDSessionResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to get certificate and session ID for signing with Smart-ID.

<br><a name="smartid_getsignature"></a></br>
## getSignature
Requests signature for Smart-ID

SIDRequest.swift, protocol SIDRequestProtocol
#### Syntax
```swift
func getSignature(baseUrl: String, documentNumber: String, requestParameters: SIDSignatureRequestParameters, trustedCertificates: [String]?, completionHandler: @escaping (Result<SIDSessionResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Smart-ID. Path "/certificate/pno/{country}/{nationalIdentityNumber}" will be added to the base URL.
| documentNumber | ```String``` | User country
| requestParameters | [```SIDCertificateRequestParameters```](#sksigninglib_constants_blocks) | Parameters that are sent to the service.
| trustedCertificates | ```[String]?``` | Certificates to trust
| completionHandler | [```Result<SIDSessionResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to get session ID for signing with Smart-ID.

<br><a name="smartid_getsessionstatus"></a></br>
## getSessionStatus
Requests session status and response for Smart-ID

SIDRequest.swift, protocol SIDRequestProtocol
#### Syntax
```swift
func getSessionStatus(baseUrl: String, sessionId: String, timeoutMs: Int?, trustedCertificates: [String]?, completionHandler: @escaping (Result<SIDSessionStatusResponse, SigningError>) -> Void)
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ------ |
| baseUrl | ```String``` | The base URL for Smart-ID. Path "/certificate/pno/{country}/{nationalIdentityNumber}" will be added to the base URL
| sessionId | ```String``` | Session ID retrieved from signature response
| timeoutMs | ```Int?``` | Timeout interval to poll session status (milliseconds)
| trustedCertificates | ```[String]?``` | Certificates to trust
| completionHandler | [```Result<SIDSessionStatusResponse, SigningError>```](#sksigninglib_constants_blocks) | Callback handling on request response.
#### Return value
None
#### Remarks
This is method is used to poll as long as Smart-ID signing service responds.

<br><a name="smartid_validatesignature"></a></br>
## Validate signature (MoppLib)
Validate signature after successful Smart-ID response. **MoppLib** framework must be used.

<br><a name="smartid_issignaturevalid"></a></br>
### isSignatureValid
MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
+ (void)isSignatureValid:(NSString *)cert signatureValue:(NSString *)signatureValue success:(BoolBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ---- |
| cert | ```NSString*``` | Certificate in base64 format
| signatureValue | ```NSString*``` | Signature value from Smart-ID successful response
| success | [```BoolBlock```](#constants_blocks) | ```YES``` if validation is successful, ```NO ``` otherwise
| failure | [```FailureBlock```](#constants_blocks) | Called when validating signature fails
#### Return value
None
#### Remarks
This method validates Smart-ID signature






<br><a name="sksigninglib_constants"></a></br>
### <span style="color:#006EB5">Constants and types</span>

<br><a name="sksigninglib_constants_blocks"></a></br>
## Block type definitions

| Type | Description
| ------ | ------ |
| CertificateRequestParameters | Object needed to send to Mobile-ID service to request user certificate
| CertificateResponse | Certificate will be returned on successful response
| SessionRequestParameters | Object needed to send to Mobile-ID service to request session ID
| SessionResponse | Session ID will be returned on successful response
| PollingProcess | Determines if polling authentication or signing request
| SessionStatusRequestParameters | Object needed to send to Mobile-ID service to request session status
| SessionStatusResponse | Returns session signature on successful response
| SIDCertificateRequestParameters | Object needed to send to Smart-ID service to request session ID
| SIDSessionResponse | Returns session ID on successful response
| SIDSignatureRequestParameters | Relying party UUID and relying party name that are sent to Smart-ID service
| SIDSessionStatusResponse | Returns session signature on successful response
| SigningError | Object returned on operation failure




<br><a name="sksigninglib_request_objects"></a></br>
## <span style="color:#006EB5">Request objects</span>
SkSigningLib request objects

<br><a name="certificate_request_parameters"></a></br>
## CertificateRequestParameters
CertificateRequestParameters.swift, struct CertificateRequestParameters
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| relyingPartyUUID | ```String``` | Relying party UUID
| relyingPartyName | ```String``` | Relying party name
| phoneNumber | ```String``` | Phone number
| nationalIdentityNumber | ```String``` | Personal code


<br><a name="session_request_parameters"></a></br>
## SessionRequestParameters
SessionRequestParameters.swift, struct SessionRequestParameters
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| relyingPartyName | ```String``` | Relying party name
| relyingPartyUUID | ```String``` | Relying party UUID
| phoneNumber | ```String``` | Phone number
| nationalIdentityNumber | ```String``` | Personal code
| hash | ```String``` | Hash to be sent to Mobile-ID service
| hashType | ```String``` | Hash type (eg. SHA256)
| language | ```String``` | Language (eg. EST)
| displayText | ```String?``` | Text to display on user's phone
| displayTextFormat | ```String?``` | Display format (eg. GSM-7)

<br><a name="pollingprocess_request"></a></br>
## enum PollingProcess
RequestMethod.swift
#### Syntax
```swift
PollingProcess.SIGNING
```
#### Entries
| Name  | Description
| ---- | ---- |
| AUTHENTICATION | Poll for authentication (not supported)
| SIGNING | Poll for signing

<br><a name="certificate_request_parameters"></a></br>
## SessionStatusRequestParameters
SessionStatusRequestParameters.swift, struct SessionStatusRequestParameters
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| sessionId | ```String``` | Session ID retrieved from session request
| timeoutMs | ```String``` | Timeout interval to poll session status (milliseconds)

<br><a name="sid_certificate_request_parameters"></a></br>
## SIDCertificateRequestParameters
SIDCertificateRequestParameters.swift, struct SIDCertificateRequestParameters
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| relyingPartyName | ```String``` | Relying party name
| relyingPartyUUID | ```String``` | Relying party UUID

<br><a name="sid_signature_request_parameters"></a></br>
## SIDSignatureRequestParameters
SIDSignatureRequestParameters.swift, struct SIDSignatureRequestParameters
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| relyingPartyName | ```String``` | Relying party name
| relyingPartyUUID | ```String``` | Relying party UUID
| hash | ```String``` | Hash to be sent to Smart-ID service
| hashType | ```String``` |  Hash type (eg. SHA256)
| displayText | ```String?``` | Text to display on user's phone
| requestProperties | ```SIDSignatureRequestParametersProperties?``` | Relying party UUID

<br><a name="sid_signature_request_parameters_properties"></a></br>
## SIDSignatureRequestParametersProperties
SIDSignatureRequestParameters.swift, struct SIDSignatureRequestParametersProperties
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| vcChoice | ```String``` | Verification code choice


<br><a name="sksigninglib_response_objects"></a></br>
## <span style="color:#006EB5">Response objects</span>
SkSigningLib response objects

<br><a name="certificate_response_parameters"></a></br>
## CertificateResponse
CertificateResponse.swift, struct CertificateResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| result | ```ResponseResult?``` | ```OK``` if certificate is valid, ```NOT_FOUND ``` or ```NOT_ACTIVE ``` otherwise
| cert | ```String?``` | Certificate in base64 if response is successful
| time | ```String?``` | Request time if response is successful
| traceId | ```String?``` | Trace ID if response is successful
| error | ```String?``` | Error description if response is unsuccessful
#### ResponseResult enum
| Name | Description
| ---- | ----- | ---- |
| OK | Result is successful
| NOT_FOUND |  Mobile-ID account not found
| NOT_ACTIVE | Mobile-ID account not active

<br><a name="session_response_parameters"></a></br>
## SessionResponse
SessionResponse.swift, struct SessionResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| sessionID | ```String?``` | Session ID will be returned if response is successful
| time | ```String?``` | Request time if response is successful
| traceId | ```String?``` | Trace ID if response is successful
| error | ```String?``` | Error description if response is unsuccessful

<br><a name="sessionstatus_response_parameters"></a></br>
## SessionStatusResponse
SessionStatusResponse.swift, struct SessionStatusResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| state | ```SessionResponseState``` | Determines if session is running or has completed
| result | ```SessionResultCode?``` | Session result. ```OK``` on successful response 
| signature | ```SessionResponseSignature?``` | Returned signature value
| cert | ```String?``` | Certificate in base64 if response is successful
| time | ```String?``` | Request time if response is successful
| traceId | ```String?``` | Trace ID if response is successful
| error | ```String?``` | Error description if response is unsuccessful
#### SessionResponseState enum
| Name | Description
| ---- | ----- |
| RUNNING | Session is still processing
| COMPLETE | Session processing has finished
#### SessionResultCode enum
| Name | Description
| ---- | ----- |
| OK | Session result successful
| TIMEOUT | Session has timed out
| NOT_MID_CLIENT | Account does not have Mobile-ID
| USER_CANCELLED | User has cancelled signing process
| SIGNATURE_HASH_MISMATCH | Signature hash mismatched
| PHONE_ABSENT | SIM card is not available
| DELIVERY_ERROR | Error when sending SMS
| SIM_ERROR | Invalid response from SIM card

<br><a name="session_response_signature_parameters"></a></br>
## SessionResponseSignature
SessionResponseSignature.swift, struct SessionResponseSignature
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| value | ```String``` | Signature value
| algorithm | ```String``` | Signature algorithm

<br><a name="sid_session_response"></a></br>
## SIDSessionResponse
SIDSessionResponse.swift, struct SIDSessionResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| sessionID | ```String``` | Session ID to poll for status

<br><a name="sid_session_status_response"></a></br>
## SIDSessionStatusResponse
SIDSessionStatusResponse.swift, struct SIDSessionStatusResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ---- |
| state | ```SIDSessionStatusResponseState``` | Determines if session is running or has completed
| result | ```SIDSessionStatusResponseResult?``` | Session result. ```OK``` on successful response with documentNumber
| signature | ```SIDSessionStatusResponseSignature?``` | Returned signature value
| cert | ```SIDSessionStatusResponseCertificate?``` | Returned certificate value with level

<br><a name="sid_session_status_response_result"></a></br>
## SIDSessionStatusResponseResult
SIDSessionStatusResponse.swift, struct SIDSessionStatusResponseResult
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| endResult | ```SIDSessionStatusResponseState``` | Returned session status. ```OK``` for successful response
| documentNumber | ```SIDSessionStatusResponseResult?``` | User document number
#### SIDSessionStatusResponseCode enum
| Name | Description
| ---- | ----- |
| OK | Successful response
| USER_REFUSED | User refused to continue
| TIMEOUT | Session has timed out
| DOCUMENT_UNUSABLE | Unknown error
| WRONG_VC | Incorrect verification code choice

<br><a name="sid_session_status_response_signature"></a></br>
## SIDSessionStatusResponseSignature
SIDSessionStatusResponse.swift, struct SIDSessionStatusResponseSignature
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| value | ```String``` | Signature value
| algorithm | ```String``` | Signature algorithm

<br><a name="sid_session_status_response_certificate"></a></br>
## SIDSessionStatusResponseCertificate
SIDSessionStatusResponse.swift, struct SIDSessionStatusResponseCertificate
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| value | ```String``` | Certificate value
| certificateLevel | ```String``` | Certificate level


<br><a name="constants_errorcode"></a></br>
## enum SigningError
SigningError.swift
#### Syntax
```swift
SigningError.generalError
```
#### Entries
| Name | Description
| ------ | ---- |
| invalidURL | URL is not valid
| noResponseError | No response, no Internet connection
| generalError | General error
| generalSignatureAddingError | Error when adding signature to container
| invalidSSLCert | SSL certificate is invalid
| notFound | Account not found
| notActive | Account not active
| parameterNameNull | Required parameter is empty
| userAuthorizationFailed | Failed to authorize user
| methodNotAllowed | Method not allowed response error
| internalError | Internal error on server side
| hashLengthInvalid | Invalid hash length
| hashEncodingInvalid | Invalid hash encoding
| sessionIdMissing | Session ID missing
| sessionIdNotFound | Session ID not found
| exceededUnsuccessfulRequests | Too many unsuccessful requests
| timeout | Session status timeout
| notMidClient | Not a Mobile-ID client
| userCancelled | User cancelled request
| signatureHashMismatch | Signature hash mismatch
| phoneAbsent | SIM is not available
| deliveryError | Unable to send SMS
| simError | Invalid response from SIM card
| tooManyRequests | Too many requests (Rate limiting)
| midInvalidAccessRights | Invalid relying party UUID for Mobile-ID
| sidInvalidAccessRights | Invalid relying party UUID for Smart-ID
| ocspInvalidTimeSlot | Invalid OCSP time slot
| certificateRevoked | Account certificate has been revoked
| wrongVC | Incorrect verification code choice
| documentUnusable | Unknown error
| notQualified | Invalid qualification
| oldApi | API too old
| sidTimeout | Smart-ID timeout error
| forbidden | Wrong country with RPUUID
| accountNotFound | Smart-ID account not found
