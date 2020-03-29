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

 