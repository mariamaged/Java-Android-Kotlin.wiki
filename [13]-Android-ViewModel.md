# Android - Integrating ViewModel
## 1. Configuration Changes
> The biggest thing that Android does on configuration change is destroy and recreate our activity.
- Android calls **onPause()**, **onStop()**, and **onDestroy()** on our original instance of the activity.
- Android creates a brand new instance of the activity class, using the **same Intent** that was used to create the original instance.
- Android calls **onCreate()**, **onStart()**, and **onResume()** of the new activity instance.
- The new activity appears on the screen.

## 2. What We Want...and What We Do Not Want
> We want to present a user interface that fits well with the current configuration.
> > For example, we want to take advantage of the screen space that is given to us.

> Conversely, we do not want to have a UI that fits poorly in the given space.
> > For example, in landscape mode, our layout might be too tall.
> - Even if we use a **ScrollView** to make it vertically scrollable, so the user can take steps to see the entire layout, that may or may not be user friendly.

## 3. Enter the ViewModel 
> So, a configuration change destroys and recreates our activity, by default.
- As a result, anything that is held onto uniquely by an activity instance-such as our random numbers-gets lost when we switch to the new activity instance, by default.
- What would be nice is if we could separate our activity data into groups:
    1. Part of our data, such as references to widgets, can be discarded on a configuration change, as we will need to get fresh data in the new activity.
    2. Part of our data, such as our random numbers, could be passed from the old activity instance to the new activity instance, so we can present that data again to the user.


## 4. Applying ViewModel
### 4.1 The Dependencies
- You will need to add a dependency on **androidx.lifecycle:lifecycle-extensions** to your project, in order to be able to create ViewModel instances in your activities.
- Kotlin developers will also want to add **androidx.lifecycle:lifecycle-viewmodel-ktx** as a dependency.  
   - This adds a few Kotlin-specific extension functions associated with ViewModel and related classes.
- Kotlin developers also will want to add **androidx.fragment:fragment-ktx** and **androidx.activity:fragment.ktx** as depedencies.
     - These add some Kotlin-specific extension functions to `Activity` and `Fragment`, respectively, including ones that we will use when working with ViewModel.\
&nbsp;
##### *Kotlin Project*
![enter image description here](https://lh3.googleusercontent.com/7qlL5b5Sga80hZAr87h7j7tpi3KNGF3KQwx3gZh_UX5mfk0q7--m3AWZk4PozcM_GHcOUm7GTD7k)

##### *Java Project*
![enter image description here](https://lh3.googleusercontent.com/EOcAxC-DKRl2g95Hc0R1MJ8MeDMXtuxQLU6LigNsqGkcUGukI2YE50toWuxzXADz7qGq0DsUIHVI)

### 4.2 The ViewModel
##### *Java Class*
```java
package com.mariamaged.viewmodel;

import java.util.ArrayList;
import java.util.Random;
import androidx.lifecycle.ViewModel;

public class ColorViewModel extends ViewModel {
	private final Random random = new Random();
	final List<Integer> numbers = buildItems();

	private List<Integer> buildItems() {
		ArrayList<Integer> result = new ArrayList<>(25);
		for(int i = 0; i < 25; i++) result.add(random.nextInt());
		return result;
	}
}
```
##### *Kotlin*
```kotlin
package com.mariamaged.viewmodel

import androidx.lifecycle.ViewModel
import java.util.*

class ColorViewModel : ViewModel() {
	private val random = Random()
	val numbers = List(25) { random.nextInt() }
}
```
- Our random numbers are now created in the **ColorViewModel**, via **`property initializers`**.
- Otherwise, our ColorViewModel is fairly unremarkable.

## 5. Using the ViewModel
- Our activity can get its instance of **ColorViewModel** from a **ViewModelProvider**, which we can create using an ordinary constructor.
- On that, we can call get() to retrieve our **ColorViewModel**.
- We need to pass the **Java class object** for our ColorViewModel as a parameter to get().
##### *Java*
```java
setContentView(R.layout.activity_main);

RecyclerView items = findViewById(R.id.items);
ColorAdapter adapter = new ColorAdapter(getLayoutInflater());
ColorViewModel vm = new ViewModelProvider(this).get(ColorViewModel.class);

adapter.submitList(vm.numbers);
items.setLayoutManager(new LinearLayoutManager(this);
items.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));
items.setAdapter(adapter);
```

##### *Kotlin*
- In Kotlin, the **activity-ktx** library gives us a viewModels property delegate that we can use:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
super.onCreate(savedInstanceState)
setContentView(R.layout.activity_main)

val vm: ColorViewModel by viewModel()

items.apply {
	layoutManager = LinearLayoutManager(this@MainActivity)
	addItemDecoration(DividerItemDecoration(this@MainActivity, DividerItemDecoration.VERTICAL))
	adapter = ColorAdapter(layoutInflater).apply {
		submitList(vm.numbers)
	}	
  }

	Log.d(TAG, "onCreate() called!")
}
```

## 6. The Results
> If you run this sample app, and you rotate the screen, the random numbers are the same.
- The reason this works is that we have the same **ColorViewModel instance** in both:
   - The old activity (before the configuration change).
   - The new activity (after the configuration change).
- Since our **ColorViewModel** holds our data, our `data` is `retained` across the configuration change, so we have the same numbers in both the old and new activity.

## 7. ViewModel and the Lifecycle
- Our **MainActivity** also has calls to **Log.d()** in the main lifecycle functions.
### 7.1 Code
##### *Java*
```java
package com.mariamaged.viewmodel;

import android.os.Bundle;
import android.util.Log;
import androidx.appcompat.app.AppCompatActivity;
import androidx.lifecycle.ViewModelProvider;
import androidx.recyclerview.widget.RecyclerView;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.DividerItemDecoration;

public class MainActivity extends AppCompatActivity {
	private static final String TAG = "ViewModel";
	@Override
	protected void onCreate(Bundle savedInstanceState) {	
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);

		RecyclerView items = findViewByid(R.id.items);
		ColorViewModel vm = new ViewModelProvider(this).get(ColorViewModel.class);
		ColorAdapter adapter = new ColorAdapter(getLayoutManager());

		adapter.submitList(vm.numbers);
		items.setLayoutManager(new LinearLayoutManager(this));
		items.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));
		items.setAdapter(adapter);

		Log.d(TAG, "onCreate() called!");
	}

	@Override
	protected void onStart() {
		super.onStart();
		Log.d(Tag, "onStart() called");
	}

	@Override
	protected void onResume() {
		super.onResume();
		Log.d(TAG, "onStart() called!");
	}

	@Override
	protected void onPause() {
		Log.d(TAG, "onPause() called!");

		super.onPause();
	}

	@Override
	protected void onStop() {
		Log.d(TAG, "onStop() was called!");
		
		super.onStop();
	}

	@Override
	protected void onDestroy() {
		Log.d(TAG, "onDestroy() was called!");
		
		super.onDestroy();
	}
}
```


```kotlin
package com.mariamaged.viewmodel

import android.os.Bundle
import android.util.Log
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.DividerItemDecoration
import androidx.recyclerview.widget.LinearLayoutManager
import kotlinx.android.synthetic.main.activity_main.*

private const val TAG = "ViewModel"

class MainActivity : AppCompatActivity() {
	override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState)
		setContentView(R.layout.activity_main)

		val vm: ColorViewModel = by viewModels()
		
		items.apply {
			layoutManager = LinearLayoutManager(this@MainActivity)
			addItemDecoration(DividerItemDecoration(this@MainActivity, DividerItemDecoration.VERTICAL))
			adapter = ColorAdapter(layoutInflater).apply {
			submitList(vm.colors)
		}
	}
	Log.d(TAG, "onCreate() was called!")
}

	override fun onStart() {
		super.onStart()
		
		Log.d(TAG, "onStart() was called")
	}

	override fun onResume() {
		super.onResume()
		
		Log.d(TAG, "onResume() was called!")
	}

	override fun onPause() {	
		super.onPause()
		
		Log.d(TAG, "onPause() was called!")
	}

	override fun onStop() {
		super.onStop()
		
		Log.d(TAG, "onStop() was called!")
	}

	override fun onDestroy() {
		super.onDestroy()

		Log.d(TAG, "onDestroy() was called!")
	}
}
```
### 7.2 Log Results

    After the activity is launched.
![enter image description here](https://lh3.googleusercontent.com/EtQZ12Xl8Ot37zEGE71gzd7nEt6IZz2fl0BEV2uAhREULkPu_rWlDGkQM5IjhyVMXD74itsFIwBe)

***

    Rotating the screen (configuration changes).
![enter image description here](https://lh3.googleusercontent.com/rdouQJpKVb2AibVJLH3xL6KqC04XygZayb-cF1bIF5o_f_gVIKh-B7QLzNbwRi4PYeAlts7-2UKM)

***

    Pressing the BACK button.

![enter image description here](https://lh3.googleusercontent.com/qj_xr3hKKmu9O2aW4Vije_O3sAfWHqlUuGX8RU4SQ34GXivSJF5BEjCCEsVafvA5RiMoVjNzEGBe)

- If we wanted, we could override **`onCleared()`** in **ColorViewModel**.
- This will be called when our activity is "really" destroyed:
    - **`onDestroy()`** was called.
    - We are not undergoing configuration change.
- In **`onCleared()`**, we could clean up anything that we needed to clean up.
  - Often, there is nothing that you need to clean specifically - after all, the **ViewModel** will get **garbage-collected**.
  - However, sometimes your ViewModel might hold references onto things that should be cleaned up, as:
     - References to threads, Kotlin coroutines, and the like.
     - Open internet connections to some server.
     - Open references to local databases.
     - And so on.
  - To the extent that your ViewModel has those, onCleared() is where you would release those things, such as `disconnecting from the server`.
 
### 7.3 Changing Data in the ViewModel
> In our 25-random numbers example, the data never changed.
> > However, it is not very realistic.
> - Most of the time, our data changes when the user uses the app, and we need our viewmodel to handle that.

#### 7.3.1 New Example
![enter image description here](https://lh3.googleusercontent.com/UNkIY8XJhoxwjozXeEMNtJppOFzwgO0_CFAfoC3RPKtwBw0r7ZbMMeQOTY8Hj74U6CMOnjY2lUpf)
- Each row in the list now shows four pieces of data:
   - The **lifecycle method** that was called (e.g., **`onCreate()`**).
   - The number of seconds since the app was started when the event occurred (e.g., 0:00 for initial events).
   - A **random number** identifying the activity (in the upper right corner).
   - A **random number** identifying the viewmodel (in the lower right corner).

#### 7.3.2 The Event Model
##### *Java*
```java
package com.mariamaged.lifecycle;

import android.os.SystemClock;

class Event {
	final long timestamp = SystemClock.elapsedTime();
	final String message;
	final int activityHash;
	final int viewmodelHash;

	Event(String message, int activityHash, int viewmodelHash) {
		this.message = message;
		this.activityHash = activityHash;
		this.viewmodelHash = viewmodelHash;
	}
}
```

##### *Kotlin*
```kotlin
package com.mariamaged.lifecycle

import android.os.SystemClock

data class Event(
	val message: String,
	val activityHash: Int,
	val viewmodelHash: Int,
	val timestamp: Long = SystemClock.elapasedRealTime()
)
```

#### 7.3.3 The new RecyclerView Bits
![enter image description here](https://lh3.googleusercontent.com/sukvZy1XhjyjuJyTu-Mder5ZpniM8G4POaNA0sNuHmTbusej01vSkZuFNunpm8FuXGf8xOmrch11)
![enter image description here](https://lh3.googleusercontent.com/sMMSmddCeIp9v4itQdtc8nuufzU3KR8R-eb1U1AYxsH2znW-OeZDkZilhF0jA_XJdWBrG_Im0-uV)
- Each piece of data is represented with a **TextView**.
> - The two hash values are anchored to the "end" side of the ConstraintLayout, with the activityHash on the top and the viewmodelHash on the bottom.
> - The timestamp widget is anchored on the "start" side of the ConstraintLayout, centered between the top and the bottom.
> - And the message widget is centered in the remaining space, using a Barrier to determine where the hashes start.

![enter image description here](https://lh3.googleusercontent.com/VN4M_34imjhbk8vunlC1QKp1MbH6mn0OCUd-cB7RiyN4m2o0BVfislJMXkk23GCU3exQdNZYyQYz)

- Note that we dropped the:
   - **`android:clickable`**.
   - **`android:focusable`**.
   - **`android:background`**.
- That allows the viewholder class, **EventViewHolder**, to just focus on populating the widgets for its row.
#### 7.3.4 EventViewHolder
##### *Java*
```java
package com.mariamaged.lifecycle;

import android.text.format.DateUtils;
import android.view.View;
import android.widget.TextView;
import androidx.recyclerview.widget.RecyclerView;

class EventHolder extends RecyclerView.ViewHolder {
	private final TextView timestamp, message, activityHash, viewmodelHash;
	private final long startTime;

	EventHolder(View row, long startTime) {
		super(row);

		this.startTime = startTime;
		timestamp = row.findViewById(R.id.timestamp);
		message = row.findByViewId(R.id.message);
		activityHash = row.findViewById(R.id.activityHash);
		viewmodelHash = row.findViewById(R.id.viewmodelHash);
	}

	void bindTo(Event event) {
		long elapsedSeconds = (event.timestamp - startTime)/1000;

		timestamp.setText(DateUtils.formatElapsedTime(elapsedSeconds));
		message.setText(event.message);
		activityHash.setText(event.message);
		activityHash.setText(Integer.toHexString(event.activityHash));
		viewmodelHash.setText(Integer.toHextString(event.viewmodelhash)); 
	}
}
```

##### *Kotlin*
```kotlin
package com.mariamaged.lifecycle

import android.text.format.DateUtils
import android.view.View
import androidx.recyclerview.widget.RecyclerView
import kotlinx.android.synthetic.main.row.view.*

class EventViewHolder(row: View, private val startTime: Long) : RecyclerView.ViewHolder(row){
	private val timestamep: TextView = row.timestamep
	private val message: TextView = row.message
	private val activityHash: TextView = row.message
	private val viewmodelHash: TextView = row.viewmodelHash

	fun bindTo(event: Event) {
		val elapsedSeconds = (event.timestamp - startTime)/100

		timestamp.text = DateUtils.formatElapsedTime(elapsedSeconds)
		message.text = event.message
		activityHash.text = Integer.toHexString(event.activityHash_
		viewmodelHash.text = Integer.toHexString(event.viewmodelHash)
	}
}
```
- For the timestamp, we use **DateUtils.formatElapsedTime()**.
   - This is a **`utility method`** provided by Android that format a **number of seconds** into an **HH:MM:SS** format to show the elapsed time.
- **<u>Note:</u>** the Event value for timestamp is in **`milliseconds`**, as is the startTime value that is being passed into EventHolder, so we need to divide our net time by 1000 to convert the milliseconds to seconds.


#### 7.3.5 EventAdapter
##### *Java*
```java
package com.mariamaged.lifecycle;

import android.os.SystemClock;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import androidx.annotation.NonNull;
import androidx.recyclerview.widget.DiffUtil;
import androidx.recyclerview.wiget.ListAdapter;


class EventAdapter extends ListAdapter<Event, EventHolder> {
	private final LayoutInflater inflater;
	private final long startTime;

	EventAdapter(LayoutInflater inflater, long startTime) {
		super(DIFF_CALLBACK);
		
		this.inflater = inflater;
		this.startTime = startTime;
	}

	@NonNull
	@Override
	public EventViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
	View row = inflater.inflate(R.layout.row, parent, false);
	return new EventViewHolder(row, startTime);
}

	@Override
	public void onBindViewHolder(@NonNull EventViewHolder holder, int position) {
		holder.bindTo(getItem(position));
}

	private static final DiffUtil.ItemCallback<Event> DIFF_CALLBACK = new DiffUtil.ItemCallback<Event>() {
	@Override
	public boolean areItemsTheSame(@NonNull Event oldEvent, @NonNull Event newEvent) {
		return oldEvent == newEvent;
}
	@Override
	public boolean areContentsTheSame(@NonNull Event oldEvent, @NonNull Event newEvent) {
		return oldEvent.timestamp == newEvent.timestamp &&
		oldEvent.message.equals(newEvent.message) &&
		oldEvent.activityHash == newEvent.activityHash &&
		oldEvent.viewmodelHash == newEvent.viewmodelHash;
}
}
}
```

##### *Kotlin*
```kotlin
package com.mariamaged.lifecycle

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter

internal class EventAdapter(
	private val inflater: LayoutInflater,
	private val startTime: Long
) : ListAdapter<Event, EventHolder>(EventDiffer) {
	
	override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) {
	val row = inflater.inflate(R.id.row, parent, false)
	return EventHolder(row, startTime)
}

   override fun onBindViewHolder(holder: EventViewHolder, position: int) = holder.bindTo(getItem(position))

	private object EventDiffer : DiffUtil.ItemCallback<Event>() {
		override fun areItemsTheSame(oldEvent: Event, newEvent: Event) = oldEvent === newEvent
		override fun areContentsTheSame(oldEvent: Event, newEvent: Event) = oldEvent == newEvent
}
}
```
- **<u>Note:</u>** for our DiffUtil.ItemCallback implementation, we use **`identity equality`** to determine whether the items are the same and **`content equality`** to determine if the contents are the same.
- Here, though, we have more substantial language differences:

| |  Java| Kotlin  |
|--|--|--|
|  Identity Equality|==  |  We have to examine each one of the Event fields ourselves in the areContentsTheSame() |
| Content Equality | === | We use object equality (==) for our Event, since it is a data class and generates an equal function that compares each property for us.  |




#### 7.3.6 The EventViewModel
- Our **ViewModel** is now called **EventViewModel**, and it has two properties:
   - **`events`**, which is a list of events that we have to date.
   - **`startTime`**, which is the time when the EventViewModel is created, once again obtained via **`SystemClock.elapsedRealTime()`**.

##### *Java*
```java
package com.mariamaged.lifecycle;

import android.os.SystemClock;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import androidx.lifecycle.ViewModel;

public class EventViewModel extends ViewModel {
	final List<Event> events = new ArrayList<>();
	final long startTime = SystemClock.elapsedtime();
	private final int id = new Random().nextInt();

	void addEvent(String message, int activityHash) {
		events.add(new Event(message, activityHash, id));
	}

	@Override
	protected void onCleared() {
		events.clear();
	}
}
```

##### *Kotlin*
```kotlin
package com.mariamaged.lifecycle

import android.os.SystemClock
import androidx.lifecycle.ViewModel
import java.util.*

class EventModel : ViewModel() {
	val events: MutableList<Event> = mutableListOf()
	val startTime = SystemClock.elapsedRealTime()
	private val id = Random().nextInt()

	fun addEvent(message: String, activityHash: Int) = events.add(Event(message, activityHash, id))

	override fun onCleared() = events.clear()
}
```
- We also have:
   - **`addEvent()`**, to record an event when it occurs.
   - **`onCleared()`**, to clear the event list when the **EventViewModel** is no longer being used.

> **<u>Note:</u>** The onCleared() implementation is unnecessary, as the `events list` would be `garbage-collected` when the EventViewModel is.

#### 7.3.7 Updating the EventViewModel
##### *Java*
```java
package com.mariamaged.lifecycle;

import android.os.Bundle;
import java.util.ArrayList;
import java.util.Random;
import androidx.appcompat.app.AppCompatActivity;
import androidx.lifecycle.ViewModelProvider;
import androidx.recyclerview.widget.DividerItemDecoration;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;


public class MainActivity extends AppCompatActivity {
	private EventAdapter adapter;
	private EventViewModel vm;
	private final int id = new Random().nextInt();

	@Override
	protected void onCreate(Bundle savedInstance) {
		super.onCreate(savedIns]tanceState);
		setContentView(R.layout.activity_main);

		RecyclerView items = findViewById(R.id.items);

		vm = new ViewModelProvider(this).get(EventViewModel.class);
		adapter = new EventAdapter(getLayoutManager(), vm.startTime);
		addEvent("onCreate()");

		items.setLayoutManager(new LinearLayoutManager(this));
		items.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));
		items.setAdapter(adapter);
}

	@Override
	protected void onStart() {
		super.onStart();
		addEvent("onStart()");
	}

	@Override
	protected void onResume() {
		super.onResume();
		addEvent("onResume()");
}

	@Override
	protected void onPause() {
		super.onPause();
		addEvent("onPause()");
}

	@Override
	protected void onStop() {
		super.onStop();
		addEvent("onStop()");
}

	@Override
	protected void onDestroy() {
		super.onDestroy();
		addEvent("onDestroy()");
}

	private void addEvent(String message) {
		vm.addEvent(message, id);
		adaper.submitList(new ArrayList<>(vm.events));
}
}
```

##### *Kotlin*
```kotlin
package com.mariamaged.lifecycle
import android.os.Bundle;
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.DividerItemDecoration
import androidx.recyclerview.widget.LinearLayoutMaanger
import java.util.*
import kotlin.collectios.ArrayList
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {
	private lateinit var adapter: EventAdapter
	private val vm: EventViewModel by viewModels()
	private val id = Random().nextInt()
	
	override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.main_activity)

		adapter = EventAdapter(layoutInflater, vm.startTime)
		addEvent("onCreate()")
		
		items.apply {
			layoutManager = LinearLayoutManager(this@MainActivity)
			addItemDecoration(DividerItemDecoration(this@MainActivity, DividerItemDecoration.VERTICAL))
	}
	items.adapter = adapter
}

	override fun onStart() {
		super.onStart()
		addEvent("onStart()")
	}
	override fun onResume() {
		super.onResume()
		addEvent("onResume()")
	}
	override fun onPause() {
		super.onPause()
		addEvent("onPause()")
}
	override fun onStop() {
		super.onStop()
		addEvent("onStop()")
}
	override fun onDestroy() {
		super.onDestroy()
		addEvent("onDestroy()")
}

	fun addEvent(message: String) {
		vm.addEvent(message, id)
		adapter.submitList(ArrayList(vm.events))
}
}
```

- **<u>Note 1:</u>** addEvent() also calls submitList() on our **EventAdapter**, to update the RecyclerView when we add events to the list.
    - This requires us to hold onto the (1) EventAdapter and (2) EventViewModel in properties of the activity, rather than just using them as local variables in onCreate().\
 &nbsp;
 - **<u>Note 2:</u>** when addEvent() calls submitList(), it creates a `new ArrayList()` from the events.
    - That is because ListAdapter and submitList() will `"short circuit"` the update logic if you pass the `same List` to submitList() that you did the previous call.
    - ListAdapter assumes that nothing needs to be done in that case, as ListAdapter assumes that the list *contents* did not change.
    - To get past this, we have to pass in a brand-new ArrayList object each time.

#### 7.3.8 The Result
![enter image description here](https://lh3.googleusercontent.com/qgjGF3FGHTD7Ex7Z_8P8q2s3dAY66k6viR7WaEY340r-i4_Zhd1S7g58Qlt0EKthFT45XeXm7fi3)

## 8. ViewModel and AndroidViewModel
> Sometimes, your ViewModel could really use a **`Context`**.
- For example, you might need to `format some data` using a `string resource`, and the only to get a string resource is through a Context.
- If you need a Context in your ViewModel, Google's official solution is **`AndroidViewModel`**.
- This offers a **`getApplication()`** function that you can call to retrieve the **Application** singleton.