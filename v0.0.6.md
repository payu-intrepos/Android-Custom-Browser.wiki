Welcome to the Android-Custom-Browser wiki!

## For Android Studio (without sdk)

######1. Download the [CustomBrowser-release.aar](https://github.com/payu-intrepos/Android-Custom-Browser/blob/master/CustomBrowser-release.aar) file from github. 

######2. Import CustomBrowser as a module. 

######3. Make sure that app has a module dependency on CustomBrowser. 

######4. Make sure that you granted permission to read sms in your AndroidManifest.xml file. 

        <uses-permission android:name="android.permission.RECEIVE_SMS" />
        <uses-permission android:name="android.permission.READ_SMS" />

######5. Assign the layout as given below to your activity

        <RelativeLayout
            xmlns:android="http://schemas.android.com/apk/res/android"
            android:id="@+id/r_layout"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:gravity="center_horizontal">
         <FrameLayout
             android:id="@+id/parent"
             android:visibility="gone"
             android:layout_alignParentBottom="true"
             android:layout_width="match_parent"
             android:layout_height="wrap_content"/>
        <WebView
             android:id="@+id/webview"
             android:layout_width="match_parent"
             android:layout_height="match_parent"/>
        <LinearLayout
             android:layout_width="match_parent"
             android:id="@+id/trans_overlay"
             android:layout_height="match_parent"
             android:orientation="horizontal"
             android:background="@drawable/background_drawable">
      </LinearLayout>
 </RelativeLayout>

        
**Note:**  
i. id of frame layout should be parent  
ii. default visibility of frame layout should be “gone”.  CustomBrowser will handle the same.

######6. Make sure that your Activity is able to support Fragments (v7 support library)  

######7. Inside your Activiy onCreate() function add the following (Please make sure to change R.id.webiew to the id of your webview) 

       try {
         Class.forName("com.payu.custombrowser.Bank");
         final Bank bank = new Bank() {
           @Override
           public void registerBroadcast(BroadcastReceiver broadcastReceiver, IntentFilter
       filter) {
                 mReceiver = broadcastReceiver;
                 registerReceiver(broadcastReceiver, filter);
                }
                @Override
                public void unregisterBroadcast(BroadcastReceiver broadcastReceiver) {
                  if(mReceiver != null){
                   unregisterReceiver(mReceiver);
                   mReceiver = null;
                 }
               }
       @Override
       public void onHelpUnavailable() {
         findViewById(R.id.parent).setVisibility(View.GONE);
         findViewById(R.id.trans_overlay).setVisibility(View.GONE);
       }
       @Override
       public void onBankError() {
          findViewById(R.id.parent).setVisibility(View.GONE);
          findViewById(R.id.trans_overlay).setVisibility(View.GONE);
       }
       @Override
       public void onHelpAvailable() {
         findViewById(R.id.parent).setVisibility(View.VISIBLE);
       }
     };
     Bundle args = new Bundle();
     args.putInt("webView", R.id.webview);
     args.putInt("tranLayout",R.id.trans_overlay);
     args.putInt("mainLayout",R.id.r_layout);
     String [] list = getIntent().getExtras().getString("postData").split("&");
     String txnId = null;
     for (String item : list) {
       if(item.contains("txnid")){
       txnId = item.split("=")[1];
       break;
      }
     }
     txnId = txnId == null ? String.valueOf(System.currentTimeMillis()) : txnId;
     args.putString(Bank.TXN_ID, txnId);
     if(getIntent().getExtras().containsKey("showCustom")) {
     args.putBoolean("showCustom", getIntent().getBooleanExtra("showCustom", false));
     }
     args.putBoolean("showCustom", true);
     bank.setArguments(args);
     findViewById(R.id.parent).bringToFront();
     try {
        getSupportFragmentManager().beginTransaction().setCustomAnimations(R.anim.fade_in,
     R.anim.cb_face_out).add(R.id.parent, bank).commit();
     }catch(Exception e)
     {
       e.printStackTrace();
       finish();
     }
     webView.setWebChromeClient(new PayUWebChromeClient(bank) {});
     } catch (ClassNotFoundException e) {
       webView.getSettings().setSupportMultipleWindows(true);
       webView.getSettings().setJavaScriptCanOpenWindowsAutomatically(true);
       webView.addJavascriptInterface(new Object() {
          @JavascriptInterface
          public void onSuccess() {
          onSuccess("");
        }
        @JavascriptInterface
        public void onSuccess(final String result) {
          runOnUiThread(new Runnable() {
             @Override
             public void run() {
                Intent intent = new Intent();
                intent.putExtra("result", result);
                setResult(RESULT_OK, intent);
                finish();
              }
     //              }
             });
            }
           @JavascriptInterface
           public void onFailure() {
                onFailure("");
           }
           @JavascriptInterface
           public void onFailure(final String result) {
              runOnUiThread(new Runnable() {
                @Override
                public void run() {
                  Intent intent = new Intent();
                  intent.putExtra("result", result);
                  setResult(RESULT_CANCELED, intent);
                  finish();
                  }
                });
             }
          }, "PayU");
          webView.setWebChromeClient(new WebChromeClient() {
          });
          webView.setWebViewClient(new WebViewClient());
      }
      webView.getSettings().setJavaScriptEnabled(true);
      webView.getSettings().setDomStorageEnabled(true);
      webView.postUrl(Constants.PAYMENT_URL,            EncodingUtils.getBytes(getIntent().getExtras().getString("postData"),
      "base64"));


######8. Add following variable to class

     private WebView webView;
     private BroadcastReceiver mReceiver = null;
     boolean cancelTransaction = false;