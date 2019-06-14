# 0 Introduction
You can use this document to learn how to request Zion Vault to perform the necessary operations to serve your application.  Simply, this SDK provides two major functions：
1.  Get crypto currency account address from Zion Vault.
2.  Request Zion Vault to sign a transaction.

Zion SDK offers two approaches to integrate Zion Vault with the transaction service provided by cryptocurrency exchange services providers：

1.  Web base integration：Zion Vault loads a mobile web page that provided by exchange service provider.
2.  Application base integration：Exchange service provider implements an Android application to work with Zion Vault.

The whole cases usage will be explained in later sections.
# 1 Web based integration
## 1.1 Working environment preparation
HTC partner shall provide items below for the integration.
1.  URL of a mobile web page that can be used to do transaction related operations.
2.  Backend server for the interaction with HTC backend server.
3.  IP list of partner’s backend server.
## 1.2 JSON definition
The data payload between HTC Zion Vault and HTC partner’s exchange service will be wrapped in JSON format.  In order to transmit the JSON string, all the **binary data shall be converted into Base64 string (such as encrypted address and digital signature)**. Class definition of the deserialized JSON string  is showed below：
```java
public class JsonObject {
    
    private String apiVer;
    public String getApiVer() { return this.apiVer; }
    public void setApiVer(String apiVer) { this.apiVer = apiVer; }
        
    private String cmd;
    public String getCmd() { return this.cmd; }
    public void setCmd(String cmd) { this.cmd = cmd; }
        
    private Map<String, Object> params;
    public Map<String, Object> getParams() { return this.params; }
    public void setParams(Map<String, Object> params) { this.params = params; } 
        
    private Map<String, Object> result;
    public Map<String, Object> getResult() { return this.result; }
    public void setResult(Map<String, Object> result) { this.result = result; }
}
```
apiVer：API version number<br>
cmd：Command of the request or response<br>
params：Key/value pair of the parameters for request<br>
result：Key/value pair of the result for response<br>
## 1.3 Buying process
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/28d4ce4b1cf38cfb03eafcbe6d79a94f.png" align="middle" width="800"></p>
<u>Steps</u><br>
B1. Zion Remote load the web page through the URL provided by exchange service provider. User do the operations for buying cryptocurrency.

<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;cmd：getEncAddr<br>
&emsp;&emsp;params key：currencyType<br>
&emsp;&emsp;params value of currencyType：[btc | eth | ltc]<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;&emsp;&emsp;"cmd": "getEncAddr",<br>
&emsp;&emsp;&emsp;&emsp;"params":<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"currencyType": "btc"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
B2. Zion Remote requests the account address of the hardware wallet.<br>
B3. TZ (Trust Zone) encrypts the account address with SrvPub then sign it with TZPriv_x：<font color="blue">(SrvPub (account address) + TZPriv_x (SHA-256 (SrvPub (account address))))：ACCADDR</font><br>
B4. Zion Main responses (DIDH_x + <font color="blue">ACCADDR</font>) for request B2.<br>
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;result key：encAddr, encAddrSigned and secretIdHash<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;&emsp;&emsp;"cmd": "getEncAddr",<br>
&emsp;&emsp;&emsp;&emsp;"result":<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"resultCode ": 0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddr": "SrvPub(account address)",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddrSigned": "TZPriv_x(SHA-256(SrvPub(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash": "DIDH_x"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
B5. Zion Remote sends the payload of B4 to Exchange Server for the buying process.<br>
B6. Exchange Server requests HTC server to verify and decrypt the payload of B4.<br>
<table width="800" border="2" align="center"><tr><td>
<u>Web interface</u><br>
&emsp;&emsp;Method：POST<br>
&emsp;&emsp;URL：/exodus/kws/v1/verifyAddr<br>
&emsp;&emsp;Header name：Exodus-Auth；Header value：Cognito token<br>
&emsp;&emsp;ContentType：application/json<br>
<u>Example</u><br>
&emsp;&emsp;POST /exodus/kws/v1/verifyAddr<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"provider"："providerId",<br>
&emsp;&emsp;&emsp;&emsp;"params"：<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddr"："SrvPub(account address)",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddrSigned"："TZPriv_x(SHA-256(SrvPub(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash"："DIDH_x"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
B7. HTC Server looks up TZPub_x according to DIDH_x for verifying <font color="blue">ACCADDR</font>. For a valid <font color="blue">ACCADDR</font>, HTC Server will decrypt it then response the decrypted account address to Exchange Server.
<table width="800" border="2" align="center"><tr><td>
Http Status Code：200<br>
Body：<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"result"：<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"addr": "account address"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
<table width="800" border="2" align="center">
<tr><td>Code</td><td>Body</td><td>Description</td></tr>
<tr><td>200</td><td></td><td>Operation done</td></tr>
<tr><td>404</td><td>This device is not found</td><td>Cannot find the device with the secretIdHash</td></tr>
<tr><td>400</td><td>Mssage string</td><td>Bad Request</td></tr>
<tr><td>400</td><td>Message string</td><td>Verify encAddrSigned signature failed with ServerPrivateKey</td></tr>
<tr><td>400</td><td>Message string</td><td>Hash(encAddr) and dis-signature of encAddrSigned not equals</td></tr>
<tr><td>500</td><td>Exception message string</td><td>Server exception</td></tr>
</table>
</td></tr></table><br>
B8. Exchange Server updates the detail buying information on the web page. Once user confirms the transaction, Exchange Server will bind the DIDH_x and account address to the user.<br><br>
NOTE：

 - After the account address were bound to the user, step B2 B3 B4 B6 and B7 can be ignored in the future transaction.

## 1.4 Selling process
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/e9fed48b15295b59877befce7242712b.png" align="middle" width="800"></p>
<u>Steps</u><br>
S1. Zion Remote load the web page through the URL provided by exchange service provider. User do the operations for selling cryptocurrency.
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;cmd：getSecretIdHash<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;&emsp;&emsp;"cmd": "getSecretIdHash"<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
S2. Zion Remote requests the hashed device ID (DIDH_x) from Zion Main.<br>
S3. Zion Main responses the DIDH_x to Zion Remote.<br>
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;result key：secretIdHash<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;&emsp;&emsp;"cmd": "getSecretIdHash",<br>
&emsp;&emsp;&emsp;&emsp;"result":<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"resultCode ": 0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash": "DIDH_x"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
S4. Zion Remote passes the DIDH_x to Exchange Server for selling process.<br>
S5. Exchange Server sends the DIDH_x and account address to HTC Server for encryption and signing.<br>
<table width="800" border="2" align="center"><tr><td>
<u>Web interface</u><br>
&emsp;&emsp;Method：POST<br>
&emsp;&emsp;URL：/exodus/kws/v1/encryptAddr<br>
&emsp;&emsp;Header name：Exodus-Auth；Header value：Cognito token<br>
&emsp;&emsp;ContentType：application/json<br>
<u>Example</u><br>
&emsp;&emsp;POST /exodus/kws/v1/encryptAddr<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"provider"："providerId",<br>
&emsp;&emsp;&emsp;&emsp;"params"：<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash"："DIDH_x",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"addr"："account address"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
S6. HTC Server encrypts the account address with TZPub_x then signs it with SrvPriv：<font color="green">(TZPub_x (account address) + SrvPriv (SHA-256 (TZPub_x (account address))))：ACCADDR</font>
<table width="800" border="2" align="center"><tr><td>
Http Status Code：200<br>
Body：<br>
{<br>
&emsp;&emsp;"result"：<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"encAddr"："TZPub_x(account address)",<br>
&emsp;&emsp;&emsp;&emsp;"encAddrSigned"："SrvPriv(SHA-256(TZPub_x(account address)))"<br>
&emsp;&emsp;}<br>
}<br>
<table width="800" border="2" align="center">
<tr><td>Code</td><td>Body</td><td>Description</td></tr>
<tr><td>200</td><td></td><td>Operation done</td></tr>
<tr><td>404</td><td>This device is not found</td><td>Cannot find the device with the secretIdHash</td></tr>
<tr><td>400</td><td>Message string</td><td>Bad Request</td></tr>
<tr><td>500</td><td>Exception message string</td><td>Server exception</td></tr>
</table>
</td></tr></table><br>
S7. Exchange Server responses <font color="green">ACCADDR</font>, cryptocurrency type, amount for selling, DIDH_x (optional) and an error handling URL for request S4.<br>
S8. Zion Remote passes the payload from S7 to Zion Main.<br>
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;cmd：requestTransaction<br>
&emsp;&emsp;params key：currencyType, amount, encAddr, encAddrSigned and errorHandling<br>
&emsp;&emsp;params value of currencyType：[btc | eth | ltc]<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;"cmd": "requestTransaction",<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"currencyType": "btc",<br>
&emsp;&emsp;&emsp;&emsp;"amount": "10.1",<br>
&emsp;&emsp;&emsp;&emsp;"encAddr": "TZPub_x(account address)",<br>
&emsp;&emsp;&emsp;&emsp;"encAddrSigned": "SrvPriv(SHA-256(TZPub_x(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;"secretIdHash": "DIDH_x",<br>
&emsp;&emsp;&emsp;&emsp;"errorHandling": "https://error_handling"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
S9. Zion Main will verify <font color="green">ACCADDR</font> with SrvPub and then decrypt it with TZPriv_x. After user confirms the transaction, the transaction will be signed in TZ and then will be committed to blockchain.<br>
After the account address were bound to the user, step B2 B3 B4 B6 and B7 can be ignored in the future transaction.<br><br>
NOTE：

 - Exchange Server may bind the DIDH_x to the user after a successfully selling transaction. So, when user try to do the selling operation in next time, Exchange Server can pass the DIDH_x to Zion Vault (step S7) for checking the availability of DIDH_x (DIDH_x may be changed once the user change the device). If the DIDH_x is no longer available, Zion Vault will open the web page according to the error handling URL. Then user can re-bind the new DIDH_x in the web page.
 - Once the DIDH_x was bound to the user. Step S1, S2 and S3 can be ignored in the future transaction.

## 1.5 Communication between HTML and web view
We can find some communications between the mobile web page and Android web view (B1, B4-2, S1, S3-2 and S7-2) in buying and selling processes. We will use post message to do those communications.Reference to the following sample code for the HTML with embedded JavaScript.

```html
<html>
<p>
    <b><a onClick="sendRequest()">Click me to get user account</a>: </b><br>
    <span id="response">*</span>
</p>
<script type ='text/javascript'>

var port;
onmessage = function (e) {
    port = e.ports[0];
    port.onmessage = function (f) {
        receiveResponse(f.data);
    }
}

function receiveResponse(json) {
    document.getElementById("response").innerHTML = json;
}

function sendRequest() {

    var request = new Object();
    request.apiVer = "1.0";
    request.cmd = "getEncAddr";

    request.params = new Object();
    request.params.currencyType = "btc";
    port.postMessage(JSON.stringify(request));
}

</script>
</html>
```
NOTE：

 - sendRequest：This function can be used to post message to web view activity.
 - receiveResponse：Calling post message in web view activity will trigger onmessage event in JavaScript. So HTML side can receive the response from web view activity through recevieResponse when onmessage was triggered.
# 2. Application based integration
## 2.1 Precondition
1.&nbsp;APIs caller authentication
All Zion Vault exported functions are over Android IPC call. Due to security concern, Zion Vault is responsible for identifying the caller and rejecting all feature calls if the caller is not allowed. Exchange application must provide its SHA-256 value of the application sign key to HTC. You can type following command to find the SHA-256 value of the key that used to sign exchange application：
```bash
keytool -list -v -keystore "your key  store file" -alias "alias name of key store file"
```
Then you can find the SHA-256 in the output. For example：
```bash
AB:60:AB:0B:EB:C9:A0:68:A0:6A:C2:4A:EF:65:48:2D:90:3C:60:4A:AA:D8:28:D2:D5:C2:D5:66:3B:5F:74:99
```
2.&nbsp;Android permission
If the exchange application will NOT access to high risky APIs, an alternative way to get the Zion Vault authentication is to grant a dangerous permission permission - com.htc.wallet.permission.ACCESS_ZION by run-time.
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/photo_2019-06-11_13-50-13.jpg" align="middle" width="300"></p><br>

3.&nbsp;Binding Zion Vault service
Include IZionWalletServiceAPIs.aidl into your application project, then add binding service code in your application.
```java
//sample code to bind the explicit service.
Intent intent = new Intent();
intent.setAction("com.htc.wallet.server.ZionService");
intent.setPackage("com.htc.wallet");
context.bindService(intent, mServiceConnection, Service.BIND_AUTO_CREATE);

private IZionWalletServiceAPIs mService;
ZionServiceConnection mServiceConnection = new ZionServiceConnection();

private class ZionServiceConnection implements ServiceConnection {

    @Override
    public void onServiceConnected(ComponentName name, IBinder binder) {
        try {
            mService = IZionWalletServiceAPIs.Stub.asInterface(binder);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onServiceDisconnected(ComponentName componentName)
    {}
};
```
4.&nbsp;Use working thread to invoke Zion Vault service API
Due to Zion Vault service APIs may call to native code to do some heavy tasks, to prevent from ANR issue, please must use working thread to invoke target function of Zion Vault service.
```java
//Example : create a thread to invoke service API
String mSecretIdHash;
public void getSecretIdHash() {
    Thread t = new Thread(new Runnable() {
        @Override
        public void run() {
            try {
                mSecretIdHash = mService.getSecretIdHash();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    });
    t.start();
}
```
It is recommended to use android AsyncTask to management the call flow, main thread invoke AsyncTask (which wrap the service API call), and get the result through onPostExecute() after AsyncTask finish the task.
## 2.2 JSON definition
The same as section 1.2.
## 2.3 Buying process
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/53a5b730e216e0e18cfa8bc9ba264b9f.png" align="middle" width="800"></p>
<u>Steps</u><br>
B1. User do the operations for buying cryptocurrency.<br>
B2. Exchange App requests account address.<br>

```java
String JsonPayload = mService.getEncAddr(WvHtmlConst.VAL_BTC);
```
B3. TZ (Trust Zone) encrypts the account address with SrvPub then sign it with TZPriv_x. <font color="blue">(SrvPub (account address) + TZPriv_x (SHA-256 (SrvPub (account address))))：ACCADDR</font>
B4. Zion Main responses (DIDH_x + <font color="blue">ACCADDR</font>) for request B2.
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;result key：encAddr, encAddrSigned and secretIdHash<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;&emsp;&emsp;"cmd": "getEncAddr",<br>
&emsp;&emsp;&emsp;&emsp;"result":<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"resultCode ": 0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddr": "SrvPub(account address)",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddrSigned": "TZPriv_x(SHA-256(SrvPub(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash": "DIDH_x"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
B5. Exchange App sends the payload of B4 to Exchange Server for the buying process.<br>
B6. Exchange Server requests HTC server to verify and decrypt the payload of B4.
<table width="800" border="2" align="center"><tr><td>
<u>Web interface</u><br>
&emsp;&emsp;Method：POST<br>
&emsp;&emsp;URL：/exodus/kws/v1/verifyAddr<br>
&emsp;&emsp;Header name：Exodus-Auth；Header value：Cognito token<br>
&emsp;&emsp;ContentType：application/json<br>
<u>Example</u><br>
&emsp;&emsp;POST /exodus/kws/v1/verifyAddr<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"provider"："providerId",<br>
&emsp;&emsp;&emsp;&emsp;"params"：<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddr"："SrvPub(account address)",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"encAddrSigned"："TZPriv_x(SHA-256(SrvPub(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash"："DIDH_x"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
B7. HTC Server looks up TZPub_x according to DIDH_x for verifying <font color="blue">ACCADDR</font>. For a valid <font color="blue">ACCADDR</font>, HTC Server will decrypt it then response the decrypted account address to Exchange Server.
<table width="800" border="2" align="center"><tr><td>
Http Status Code：200<br>
Body：<br>
{<br>
&emsp;&emsp;"result"：<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"addr": "account address"<br>
&emsp;&emsp;}<br>
}<br>
<table width="800" border="2" align="center">
<tr><td>Code</td><td>Body</td><td>Description</td></tr>
<tr><td>200</td><td></td><td>Operation done</td></tr>
<tr><td>404</td><td>This device is not found</td><td>Cannot find the device with the secretIdHash</td></tr>
<tr><td>400</td><td>Mssage string</td><td>Bad Request</td></tr>
<tr><td>400</td><td>Message string</td><td>Verify encAddrSigned signature failed with ServerPrivateKey</td></tr>
<tr><td>400</td><td>Message string</td><td>Hash(encAddr) and dis-signature of encAddrSigned not equals</td></tr>
<tr><td>500</td><td>Exception message string</td><td>Server exception</td></tr>
</table>
</td></tr></table><br>
B8. Exchange Server updates the detail buying information to Exchange App. Once user confirms the transaction, Exchange Server will bind the DIDH_x and account address to the user.<br><br>
NOTE：

 - After the account address were bound to the user, step B2 B3 B4 B6 and B7 can be ignored in the future transaction.
## 2.4 Selling process
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/402f72bc914a8599e606ada18e9400b2.png" align="middle" width="800"></p>
<u>Steps</u><br>
S1. User do the operations on Exchange App for selling cryptocurrency.<br>
S2. Exchange App requests the hashed device ID (DIDH_x) from Zion Main.

```java
String DIDH_x = mService.getSecretIdHash();
```
S3. Zion Main responses DIDH_x.
S4. Exchange App passes the DIDH_x to Exchange Server for selling process.
S5. Exchange Server sends the DIDH_x and account address to HTC Server for encryption and signing.
<table width="800" border="2" align="center"><tr><td>
<u>Web interface</u><br>
&emsp;&emsp;Method：POST<br>
&emsp;&emsp;URL：/exodus/kws/v1/encryptAddr<br>
&emsp;&emsp;Header name：Exodus-Auth；Header value：Cognito token<br>
&emsp;&emsp;ContentType：application/json<br>
<u>Example</u><br>
&emsp;&emsp;POST /exodus/kws/v1/encryptAddr<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"provider"："providerId",<br>
&emsp;&emsp;&emsp;&emsp;"params"：<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"secretIdHash"："DIDH_x",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"addr"："account address"<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
</td></tr></table><br>
S6. HTC Server encrypts the account address with TZPub_x then signs it with SrvPriv：<font color="green">(TZPub_x (account address) + SrvPriv (SHA-256 (TZPub_x (account address))))：ACCADDR</font>
<table width="800" border="2" align="center"><tr><td>
Http Status Code：200<br>
Body：<br>
{<br>
&emsp;&emsp;"result"：<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"encAddr"："TZPub_x(account address)",<br>
&emsp;&emsp;&emsp;&emsp;"encAddrSigned"："SrvPriv(SHA-256(TZPub_x(account address)))"<br>
&emsp;&emsp;}<br>
}<br>
<table width="800" border="2" align="center">
<tr><td>Code</td><td>Body</td><td>Description</td></tr>
<tr><td>200</td><td></td><td>Operation done</td></tr>
<tr><td>404</td><td>This device is not found</td><td>Cannot find the device with the secretIdHash</td></tr>
<tr><td>400</td><td>Message string</td><td>Bad Request</td></tr>
<tr><td>500</td><td>Exception message string</td><td>Server exception</td></tr>
</table>
</td></tr></table><br>
S7. Exchange Server responses <font color="green">ACCADDR</font>, cryptocurrency type, amount for selling, DIDH_x (optional) and an error handling URL for request S4.<br>
S8. Exchange App requests Zion Main to do the transaction.

```java
int nRet = mService.requestTransaction(json);
```
Non-zero value of nRet indicates that there was something wrong in that transaction. Check the following example for the string parameter "json"：
<table width="800" border="2" align="center"><tr><td>
<u>String constant</u><br>
&emsp;&emsp;cmd：requestTransaction<br>
&emsp;&emsp;params key：currencyType, amount, encAddr, encAddrSigned and errorHandling<br>
&emsp;&emsp;params value of currencyType：[btc | eth | ltc]<br>
<u>Example</u><br>
&emsp;&emsp;{<br>
&emsp;&emsp;“apiVer”: “1”,<br>
&emsp;&emsp;"cmd": "requestTransaction",<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"currencyType": "btc",<br>
&emsp;&emsp;&emsp;&emsp;"amount": "10.1",<br>
&emsp;&emsp;&emsp;&emsp;"encAddr": "TZPub_x(account address)",<br>
&emsp;&emsp;&emsp;&emsp;"encAddrSigned": "SrvPriv(SHA-256(TZPub_x(account address)))",<br>
&emsp;&emsp;&emsp;&emsp;"secretIdHash": "DIDH_x",<br>
&emsp;&emsp;&emsp;&emsp;"errorHandling": "https://error_handling"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
S9. Zion Main will verify <font color="green">ACCADDR</font> with SrvPub and then decrypt it with TZPriv_x. After user confirms the transaction, the transaction will be signed in TZ and then will be committed to blockchain.

## 2.5 Get the wallet ID from Zion Vault
Your wallet App can also get the same wallet ID of Zion Vault through the API “getZionWalletId”. You can use the wallet ID to do seed related operation of Zion Vault by calling ZKMA (please reference to document “Zion Vault Key Management API” for details). For example, you can use the wallet ID to get the crypto wallet address and sign a transaction.<br>
Usage：
```java
String result = mService.getZionWalletId();
```
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"apiVer": "1",<br>
&emsp;&emsp;"cmd": "getZionWalletId",<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;"walletId": 12345678<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3002</td><td>Zion Vault is not yet created.</td></tr>
<tr><td>-3001</td><td>Terminated by user.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table><br>
The API call will cause Zion Vault popup a dialog to ask use for confirming to share the Zion Vault ID to caller App. If Zion Vault has been created, caller App will get the unique id after user’s confirmation.
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/1ddb814aff6d230463c0bacff4e4ac44.jpg" align="middle" width="300"></p><br>
In case of Zion Vault has NOT been created before. The dialog will inform user that the wallet ID is not available because target wallet is not yet created.
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/ddca6160ec3d40b4dc6cf43364b59660.jpg" align="middle" width="300"></p>
NOTE：

 - getZionWalletId is a high risky API, you have to provide the SHA-256 value of your application sign key to HTC. Reference to point 1 of chapter 2.1 for more detail.

## 2.6 Obtain the public key from Zion Vault
There is a way can retrieve specific crypto currency public key from Zion Vault directly. The public key is a kind of secret information, so please use the method carefully. After related operation done please don't keep the public key in your App space.<br>
Usage：
```java
String result = mService.getPublicKey(json_payload);
```
json_payload example：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"currencyType": "xlm"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;"publicKey": "GCTRXDS4F23NDBWKDQLEGXQN4DYN5CY2JXFY3M3PHPLU5I7ZGNE62J7Z"<br>
&emsp;&emsp;}<br>
} <br>
</td></tr></table><br>
The dialog will be prompted at the first time when the caller App is trying to get the user's agreement for sharing the public key of the specific cryptocurrency. Once the caller App had got the user agreement, the dialog won't be shown again, and caller App can get the public key directly.
<p align="center"><img src="https://github.com/htczion/ZionVaultSDK/wiki/media/7217c9957b9b55f9a84bdac95197cbc6.jpg" align="middle" width="300"></p><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3009</td><td>Invalid parameters.</td></tr>
<tr><td>-3005</td><td>Coin type is not supported.</td></tr>
<tr><td>-3002</td><td>Zion Vault is not yet created.</td></tr>
<tr><td>-3001</td><td>Terminated by user.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table>

## 2.7 Sign message
Zion Vault provides an API that can be used to sign message for Ethereum  blockchain with Zion Vault private key. The message shall be converted to HEX string before to sign it.<br>
Converting the message to HEX string：
```java
public String byteArrayToHex(byte[] a) {  
    StringBuilder sb = new StringBuilder(a.length * 2);
    for(byte b: a)
        sb.append(String.format("%02x", b));
    return sb.toString();
}

String message = "Hello world";  
String data = byteArrayToHex(message.getBytes());
```
Usage：
```java
String result = mService.signMessage(json_payload);
```
json_payload example：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"params": <br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"signMessage": <br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"path": "m\/44'\/60'\/0'\/0",<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"message": <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"version": 45,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"data": "48656c6c6f20776f726c64"<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;"signedMessage": "b4vIBNKAkk6aJkxNM44tVyN1+/XtZpo+VkARCLC8+30+Jas4U7EuvwL+9auu7LnIYwWJwJClRZkN\nyDJTnBJbURs\u003d\n"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3009</td><td>Invalid parameters.</td></tr>
<tr><td>-3002</td><td>Zion Vault is not yet created.</td></tr>
<tr><td>-3001</td><td>Terminated by user.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table>

## 2.8 Get balance
You can get the currency balance by calling getBalance API with currency type and public key.<br>
Usage：
```java
String result = mService.getBalance(json_payload);
```
json_payload example：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"currencyType": "xlm",<br>
&emsp;&emsp;&emsp;&emsp;"publicKey": "GCTRXDS4F23NDBWKDQLEGXQN4DYN5CY2JXFY3M3PHPLU5I7ZGNE62J7Z"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;"balance": "0.11112345"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3009</td><td>Invalid parameters.</td></tr>
<tr><td>-3008</td><td>Public key mismatch.</td></tr>
<tr><td>-3005</td><td>Coin type is not supported.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table><br>

## 2.9 Specific operation for Stellar
There are two APIs can be used to manage Stellar token if your App supports Stellar chain.
### 2.9.1 Availability of  Stellar token
Using hasAsset to check the availability  of the stellar token.<br>
Usage：
```java
String result = mService.hasAsset(json_payload);
```
json_payload example：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"publicKey": "GCTRXDS4F23NDBWKDQLEGXQN4DYN5CY2JXFY3M3PHPLU5I7ZGNE62J7Z",<br>
&emsp;&emsp;&emsp;&emsp;"assetCode": "LOVE",<br>
&emsp;&emsp;&emsp;&emsp;"issuerAccountId": "GCJIE4PJSFAMLNN7JZJ4J4AC5LZCF6WLN6S6GAWWVF7O3OYI2LGTLOVE"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;&emsp;&emsp;"hasAsset": true<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3012</td><td>Connect to server failed.</td></tr>
<tr><td>-3009</td><td>Invalid parameters.</td></tr>
<tr><td>-3008</td><td>Public key mismatch.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table><br>

### 2.9.2 Activation of Stellar token
Using addAsset to request Zion Vault to active the  Stellar token.<br>
Usage：
```java
String result = mService.addAsset(json_payload);
```
json_payload example：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"params":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"publicKey": "GCTRXDS4F23NDBWKDQLEGXQN4DYN5CY2JXFY3M3PHPLU5I7ZGNE62J7Z",<br>
&emsp;&emsp;&emsp;&emsp;"assetCode": "LOVE",<br>
&emsp;&emsp;&emsp;&emsp;"issuerAccountId": "GCJIE4PJSFAMLNN7JZJ4J4AC5LZCF6WLN6S6GAWWVF7O3OYI2LGTLOVE"<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
Example of the return value：
<table width="800" border="2" align="center"><tr><td>
{<br>
&emsp;&emsp;"result":<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"resultCode": 0,<br>
&emsp;&emsp;&emsp;&emsp;"errorMessage": "Operation success.",<br>
&emsp;&emsp;}<br>
}<br>
</td></tr></table><br>
None 0 value of resultCode means the operation failed：
<table width="800" border="2" align="center">
<tr><td>resultCode</td><td>errorMessage</td></tr>
<tr><td>-3012</td><td>Connect to server failed.</td></tr>
<tr><td>-3011</td><td>Operation failed.</td></tr>
<tr><td>-3009</td><td>Invalid parameters.</td></tr>
<tr><td>-3008</td><td>Public key mismatch.</td></tr>
<tr><td>-3002</td><td>Zion Vault is not yet created.</td></tr>
<tr><td>-3000</td><td>General failure.</td></tr>
</table><br>

## 2.10 Get property
For the flexibility of function expansion, Zion Vault SDK provides an API – getProperty that can be used to get more non-sensitive wallet information.  Currently only supports one property – isWalletExist. If your App is tightly coupled with Zion Vault, don’t forget to update your App UI according to the value of isWalletExist when your App is resumed.<br>
Usage：
```java
String result = mService.getProperty("isWalletExist");

if (null != result) {
    if (result.equals("1")) {
    // wallet exist
    } else {
    // wallet dosen't exist
    }
}
```
The result string "1" means wallet exist, otherwise wallet doesn't exist.
## 2.11 Zion Vault initialization
Caller App can also to trigger the initialization process of Zion Vault if Zion Vault didn’t be initialized before.  BackToCaller intent is required to let Zion invokes the caller App after wallet has been setup completed.<br>
Usage：
```java
private String START_ZION_OOBE = "com.htc.wallet.StartZionOOBE";

private void launchZionOobe(Context context, Intent BackToCaller) {

    Intent intent = new Intent(START_ZION_OOBE);
    intent.putExtra("BackToCaller", BackToCaller);
    intent.setPackage("com.htc.wallet");
    context.sendBroadcast(intent);
}
```
