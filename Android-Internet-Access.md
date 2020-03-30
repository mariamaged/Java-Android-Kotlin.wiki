# Android - Internet Access
> The expectation is that most, if not all, Android devices will have built-in Internet access.
- This could be `WiFi`, `cellular data services (EDGE, 3G, etc)`, or possibly something else entirely.\
&nbsp;
- If you want, you can drop all the way down to using `raw sockets`.
- Or, in between, you can leverage **`APIs`**-both `on-device` and from `3rd party JARs`-that give you access to specific **`protocols`**: `HTTP`, `XMPP`, `SMTP`, and so on.

## DIY HTTP
- In many cases, your only viable option for accessing some Web service or other HTTP-based resource is to `do the request yourself`.
- The **`Google-endorsed API`** for doing this nowadays in Android is to use the classic **java.net** classes for HTTP operation, centered around **HTTPUrlConnection**.

### A Sample Usage of HttpUrlConnection
- The app has a:
  - Single Activity.
  - Single ListFragment.
- The app will:
   - Load the latest block of StackOverflow questions.
   - Tagged with `android`.
- Using
  - The StackOverFlow public API.
- Those questions will be shown as in the list, and tapping on a question will bring the Web page for that question in the user's default Web browser.

#### Asking Permission
- To do anything with the internet (or a local network) from your app, you need to hold the **INTERNET** permission.
- This includes cases where you use things like **WebView**  - if your *process* needs network access, you need the **INTERNET** permisison.

    Manifest
```xml
<uses-permission android:name = "android.permission.INTERNET"/>
```

#### Creating Your Data Model
- The StackOverFlow Web Service API returns **`JSON`** in response to various queries.
- Hence, we need to create Java classes that mirror the JSON structure.
- In particular, many of the examples will be using **`Google's GSON`** to populate these data models automatically based upon its parsing of the JSON that we receive from the Web service.\
&nbsp;
 - In our case, we are going to use a `specific endpoint` of the StackOverFlow API, referred to as **/questions** after the distinguishing portion of the path.
 - The results we get for issuing a **GET request** for the URL is a **JSON** structure.

```yaml
{
   "items": [
{
"question_id": 17196927,
"creation_date": 1371660594,
"last_activity_date": 1371660594,
"score": 0,
"answer_count": 0,
"title": "ksoap2 failing when in 3G",
"tags": ["android", "ksoap2", "3g" ],
"view_count": 2, 
"owner": { 
"user_id": 773259, 
"display_name": "SparK", 
"reputation": 513, 
"user_type": "registered", 
"profile_image": "http://www.gravatar.com/avatar/ 511b37f7c313984e624dd76e8cb9faa6?d=identicon&r=PG", 
"link": "http://stackoverflow.com/users/773259/spark" 
	}, 
"link": "http://stackoverflow.com/questions/17196927/ksoap2-failing-when-in-3g", 
"is_answered": false 
} 
], 
"quota_remaining": 9991, 
"quota_max": 10000, 
"has_more": true 
}
```
- We get back a JSON object, where our questions are found under the name of **items**.
  - **items** is a JSON array of objects, where each JSON object represents a single question, with fields like `title` and `link`.
- The **questions JSON object** has an embedded owner **JSON object** with addition information.\
&nbsp;
- The key is that, by default, the data members in our Java data model must *exactly* match the **`JSON`** keys for the JSON objects.

#### Items class
```java
package com.commonsware.android.hurl;

public class Item {
	String title;
	String link;

@Overrride
public String toString() {
	return(title);
}
}
```
- However, our Web service does not return the **items** array directly.
- **items** is the key in a JSON object that is the actual JSON returned by StackOverFlow.
- So we need Java class that contains the data members we need from that outer JSON object, here named **`SOQuestions`**.

```java
package com.commonsware.android.hurl;

import java.util.List;

public class SOQuestions {
	List<Item> items;
}
```

#### A Thread for Loading
- We need to do the network I/O on a background thread, so we do not tie up the main application thread.
- To that end, the sample app has a **LoadThread** that loads our questions:

```java
package com.commonsware.android.hurl;

import android.util.Log;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;
import com.google.gson.Gson;
import org.greenrobot.eventbus.EventBus;

class LocalThread extends Thread {
	static final String SO_URL = "https://api.stackexchange.com/2.1/questions?"+"order=desc&sort=creation&site=stackoverflow&tagged=android";

@Override
public void run() {
	try {
	HttpURLConnection c = (HttpURLConnection) new URL(SO_URL).openConnection();
	try {
	InputStream in = c.getInputStream();
	BufferedReader reader = new BufferedReader(new InputStreamReader(in));
	SOQuestions questions = new Gson().fromJson(reader, SOQestions.class);	
	reader.close();

	EventBus.getDefault().post(new QuestionsLoadedEvent(questions));							
}
catch(IOException e) {
	Log.e(e.getClass().getSimpleName(), "Exception parsing JSON", e)
finally {
	c.disconnect();
}
}
catch (Exception e) { 
Log.e(getClass().getSimpleName(), "Exception parsing JSON", e); 
}
}
}
```
- LocalThread: 
   - Creates a HTTPURLConnection by creating a URL for our Stack Over Flow API endpoint and opening a connection.
   - Creates a BufferedReader wrapped around the InputStream for the HTPP connection.
   - Parses the JSON we get back from the HTTP request via a GSON instance, loading the data into an instance of our SOQuestions.
   - Close the BufferedReader (and the InputStream by extension).
   - Post a QuestionsLoadedEvent to greenbot's  EventBus, to let somebody know that our questions exist.
   - Log messages into the Logcat in case of errors.

#### QuestionsLoadedEvent
- It is a simple wrapper around an SOQuestions instance, serving as an event class form use with EventBus:
```java
package com.commonsware.android.hurl;

public class QuestionsLoadedEvent {
	final SOQuestions questions;

	QuestionsLoadedEvent(SOQuestions questions) {
	this.questions = questions;
}
}
```
### A Fragment for Questions
```java
package com.mariamaged.android.internetaccess;  
  
import android.app.ListFragment;  
import android.os.Bundle;  
import android.text.Html;  
import android.view.View;  
import android.view.ViewGroup;  
import android.widget.ArrayAdapter;  
import android.widget.ListView;  
import android.widget.TextView;  
  
import org.greenrobot.eventbus.EventBus;  
import org.greenrobot.eventbus.Subscribe;  
import org.greenrobot.eventbus.ThreadMode;  
  
import java.util.List;  
  
public class QuestionsFragment extends ListFragment {  
    private boolean loadRequested = false;  
  
    @Override  
  public void onCreate(Bundle savedInstancesState) {  
        super.onCreate(savedInstancesState);  
  
        setRetainInstance(true);  
    }  
  
    @Override  
  public void onViewCreated(View view, Bundle savedInstanceState) {  
        super.onViewCreated(view, savedInstanceState);  
        if (!loadRequested) {  
            loadRequested = true;  
            new LocalThread().start();  
        }  
    }  
  
    @Override  
  public void onResume() {  
        super.onResume();  
        EventBus.getDefault().register(this);  
    }  
  
    @Override  
  public void onPause() {  
        EventBus.getDefault().unregister(this);  
        super.onPause();  
    }  
  
    @Override  
  public void onListItemClick(ListView l, View v, int position, long id) {  
        Item item = ((ItemsAdapter) getListAdapter()).getItem(position);  
        ((Contract) getActivity()).onQuestion(item);  
    }  
  
    @Subscribe(threadMode = ThreadMode.MAIN)  
    public void onQuestionsLoaded(QuestionsLoadedEvent event) {  
        setListAdapter(new ItemsAdapter(event.questions.items));  
    }  
  
    class ItemsAdapter extends ArrayAdapter<Item> {  
        ItemsAdapter(List<Item> items) {  
            super(getActivity(), android.R.layout.simple_list_item_1, items);  
        }  
  
        @Override  
  public View getView(int position, View convertView, ViewGroup parent) {  
            View row = super.getView(position, convertView, parent);  
            TextView title = row.findViewById(android.R.id.text1);  
            title.setText(Html.fromHtml(getItem(position).title));  
  
            return row;  
        }  
    }  
  
    public interface Contract {  
        void onQuestion(Item question);  
    }  
  
  
}
```
1. **onCreate()**: 
     - We mark that the fragment should be retained, so if the activity undergoes a configuration change, this fragment `will stick around`.
2. **onViewCreated():**
    - We fork the LocalThread thread.
    - Hence, once we have our questions, our retained fragment, will hold onto that model data for us.
    - To avoid duplicating the **LocalThread**, if a configuration change occurs sometime after our fragment was initially created, we track `whether or not we have already requested our data load` via a loadRequested flag.
3. **onResume() and onPause():**
     - We register and unregister from the EventBus.
     - Our **`onQuestionsLoaded()`** method will be called when the  `QuestionsLoadedEvent` is raised by  `LocalThread`.
    - And there we hold into the loaded questions and populate the ListView.
    - We use an ItemAdapter, which knows how to render an **`Item`** as a simple **`ListView row`** showing the question title.
    - The ItemsAdapter uses **`Html.fromHtml()`** to populate the ListView rows, not because Stack OverFlow hands back titles with `HTML tags`, but because StackOverFlow back titles with `HTML entity references`, and Html.fromHtml() should handle many of those.
4. **onListItemClick():** 
   - We find the Items associated with the row that the user clicked on.
   - Then call an `onQuestion()` method on our hosting activity.
   - This activity needs to `implement` the `Contract` interface, so we can call the `onQuestion()` method on whatever activity that happens to host that fragment.

### An Activity for Orchestration
```java

```
- Hence, MainActivity is serving in an orchestration rule.
  - **QuestionsFragment** is a `local controller`, handing `direct events` raised by its `widgets` (a ListView).
  - **MainActivity** is responsible for handling a events that `trascend` an individual fragment- in this case, it `starts a browser` to view the clicked-upon question.

### Result
![enter image description here](https://lh3.googleusercontent.com/5DqzhaDI9CZ8a-sRUsW0TyczSS0NTf0qSCszg3a1d2m3jMgm6T_ZGmiM15UPn5mItEEEyJ9iljAh)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6mDuhmknIbut1OwFY0RP5AZ2VqIT-AG0TRua8oVlsSyP2rplvjBmYn5yIiFhli5LFjXnEBEjjquh)

## What Android Brings to the Table
- Google has augmented HttpUrlConnection to do more stuff to help developers.
   - It automatically uses **`GZip`** compression on requests, adding the appropriate HTTP header and automatically **`decompressing any compressed responses`**.
   - It uses `Sever Name Indication` to help work with several HTTPS hosts sharing a single API address.
   - API level **`13`** (Android 4.0) added an **`HttpResponseCache`** implementation of the **`java.net.ResponseCache`** base class, that can be installed to offer transparent caching of your HTTP requests.

#### Testing with StrictMode 
- By default, Android will crash your app with a **`NetworkOnMainThreadException`** if your try to perform `Network I/O` on the main application thread.

## What About HttpClient?
> Many developers use this, as they prefer the richer API offered by this library over the somewhat clunky approach used by `java.net`.

> This was the more stable option prior to Android 2.3.

- There are few reasons why this is no longer recommended, **`for Android 2.3 and beyond`**:
   - The core Android team is better able to `add capabilities` to the **`java.net`** implementation while maintaining `backwards compatibility`, because its API is `more narrow`.
   - The `problems` previously experienced on Android with the **`java.net`** implementation have been largely been `fixed`.
   - The  Apache HttpClient project continuously evolves its API. 
      - This means that Android will continue to fall further and further behind the leatses-and-greatest from Apache.
      - As Android insists on maintaining the best possible backward compatibility.
      - And therefore cannot take on newer-but-different HttpClient versions.
  - Google officially deprecated this API in `Android 5.1`.
  - Google officially removed this API in `Android 6.0`.

***
- If you have a legacy code that uses the HttpClient API, please consider using `Apache's standalone edition` of **HttpClient** for Android.\
&nbsp;
- And, if you cannot do any of that, and you are using Gradle for your builds (e.g., you are using Android Studio's default settings), you can use **`useLibrary 'org.apache.http.legacy'`** to the android closure to give you access to Android's stock HttpClient API:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/SN9IsrXnqWCvLSveT9vJnj5pAVxX8y1OHo0RToxcm0OWjPTmPStUokHU7oRfGTLo61zz59FZMcLV)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BJInpHUzVUCtIc3Xo19XLkNf39I8e-hXPv_cAdSPUQlAoeplYPSrlwDYNEgg14ka_wbbZb3zNiw5)

### HTTP via DownloadManager 
- If your objective is to `download some large file`, you may be better served by using **`DownloadManager`**, as it handles a lot of low-level complexities for you.
- For example,
   - If you start a download on WiFi, and the user leaves the building.
   - And the device fails over to some mobile data, you need to reconnect to the server.
   - And either start the download again or use some content negotiation to pick up from where you left.
   - **`DownloadManager`** handles that.

### Using Third-Party Libraries
- To some extent, the best answer is to not write the code yourself, but rather use some existing library that handles both the:
   - Internet I/O.
   - And any required threading.
   - And data parsing.
- This is commonplace when accessing public Web services - either because:
   -  The firm behind the Web service has released a library.
   - Or because somebody in the community has released a library for that Web service.\
 &nbsp;
 - Examples include:
   - `Using JTwitter to access Twitter's API`.
   - `Using Amazon's library to access various AWS APIs, including S3, SimpleDB, and SQS`.
   - `Using the Dropbox SDK for accessing DropBox folder and files`.

 