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



