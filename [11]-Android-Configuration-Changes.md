# Android - Coping with Configurations
## 1. What's a Configuration? And How Do They Change?
- Different pieces of Android hardware can have different capabilities, such as:
   - Different screen sizes.
   - Different screen densities (dots per inch).
   - Different number and capabilities of camera.
   - Different mix of radios (GSM? CDMA? GPS? Bluetooth? WiFi? NFC?).

> Some of these, in the eyes of the core Android team, might drive the selection of resources, like layouts or drawables.
> - Different screen sizes might drive the choice of layout.
> - Different screen densities might drive the choice of drawable (using a higher-resolution image on a higher-density device).

> Other differences - ones that do not drive the selection of resources - are not part of the device's configuration but merely are **"features"** that some devices have and other devices do not.
> - For example,
>    - Cameras and Bluetooth and WiFi are features.
>    - The core Android team does not expect that you will want different resources based on whether or not the device has a front-facing camera.

> Most of the hardware features that drive a configuration might `change on the fly`.
> - For example, the user can rotate the device and switch from **portrait** to **landscape**, while our app is still running.

## 2. Configurations and Resource Sets
- Sometimes, we still need to tell Android:
    - Some resources are to be used for a certain type of configuration, such as **"large screens"** or **"high-density screens"** or **"uses English"**.
    - Some resources are for some other configuration, for as many different configuration aspects as we wish to support.
    - Some resources are the **`default`** and are valid for any configuration.

> The way Android currently handles this is by having multiple resource directories, with the criteria for each embedded in their names.

- For example, suppose that you want to support multiple languages.
   - You will need some **`default language`**, one that will be used if your app winds up on a device whose locale is set to language that you do not support.

## 3. Implementing Resource Sets
### 3.1 Language
- As noted above, you can have different resource sets for different languages, by adding the **language code** as a **suffix** on the **`resource directory name`**.  
    - Usually, this is just applied to `res/values/(e.g., res/values-es/)`, as usually the only things that change in an app based on language settings are string resources.
    - In principle, though, you could use such language suffixes on any resource directory (e.g., `res/raw/` for English language audio clips and `res/raw-es/` for Spanish-language audio clips).\
&nbsp;\
&nbsp;
- However, languages vary by region:
   - **US English** has much common with **UK English**, but not everything (e.g., "color" versus "colour").
   - **French** as spoken in **France** differs somewhat from French as spoken in the **Quebec** province of Canada.
   - **Spanish** as spoken in **Spain** differs somewhat from Spanish as spoken in **Mexico**.
- To address this, Android supports two different systems for **`regional localization`**.
1. The classic approach was to add an **`ISO-3166-1 alpha-2`** code after the language code and `prefixed` by `r` for ("region").
    - For example, US English is res/values-en-rUS.
    - While UK English is res/values-en-rGB.
2. `Android 7.0` and higher support **BCP 47 language and locale values** as an alternative system.
    - Those get an overall b+prefix, to distinguish them from other resource set qualifiers.
       - English is res/values-b+en/.
      - US English is res/values-b+en+US/.
      - UK English is res/values-b+en+GB/.
    - However, this system has not been as popular, in part because we have so much history with the original system.\
&nbsp;
- In either case, string resource sets are **`additive`**.
- You `do not need` to have a **full set** of US English strings *and* a full set of UK English strings to support **full localization**, because many of these will be common.
- Plus, you can choose one of the regions to be the default for a particular language, so you only need resource sets and overrides for the specific strings that you need for the specific locales that concern you.\
&nbsp;
- So, for example, you could have:
   - US English strings in `res/values/` as the overall default for your app.
   - UK English strings in `res/values-en-rGB/`, for the handful of strings that you need where the British spelling or term differs from the US version.
   - Mexican Spanish strings in `res/values-es/`.
   - Spain Spanish strings in `res/values-es-rES`, for the handful of strings that you need where the Spain localization differs from the Mexican localization.

### 3.2 Screen Size and Orientation
> Web content nowadays uses **CSS media queries** to have different layout rules based on screen size, typically screen width.

- There are three three families of qualifiers that you can use:
   - **-wNNNdp**, for some number of NNN, means "use these resources when the current width of the screen is NNN density-independent pixels (dp) or larger".
   - **-hNNNdp**, for some number NNN, means "use these resources when the current height of the screen is NNN dp or larger".
   - **-swNNNdp** means use "use these resources when the *smallest width* of the screen, in any orientation, is NNN dp or larger".
- The difference between **-wNNNdp** and **-swNNNdp** is that -wNNNdp is based on the **`current width`**, and the current width of a device depends on the its **`orientation`**.
- **-swNNNdp**, by contrast, cares only what the length of the shorter screen dimension is ("smallest width") and therefore is **`independent of orientation`**.
- So you could have:
   - `res/layout/` for layout resources aimed at smaller screens.
   - `res/layout-w640dp/` for layout resources aimed at screens whose current width is 4" (640 dp) or larger.
   - `res/layout-w1120dp/` for layout resources aimed at screens whose current width is 7" (1120dp) or larger.

#### 3.2.1 What About res/layout-large?
- You will see references to other size-related resource qualifiers:
    - -small.
    - -normal.
    - -large.
    - -xlarge.
- This was the `original system` used by Android.
- However, it was `not` very `flexible`.
- `Android 3.2` added the system described above, and so most modern Android developments should use that system.

#### 3.2.2 What About res/layout-land?
- Similarly, you will see references to a -land suffix to be used for landscape resources.
   - So, `res/layout/` would be used for **portrait layouts** and `res/layout-land/` would be used for **landscape layouts**.
   - While `-land` exists and can be used, you will not see it quite as much as you might have in the early days of Android development.

### 3.3 API Level
- **-vNN**, for some value of NN, means "use these resources on devices running API level NN or higher.
   - So, `res/drawable-v24/` will be used on API Level 24+ devices and will be *ignored on older devices*.

### 3.4 Screen Density
- Similarly, we saw various mimap directories, like `res/mimap-hdpi/` and `res/mimap-xhdpi/`.
   - This too follows the same resource set system, where:
      -  **-hdpi** says "these resources were optimized for HDPI screens".
      - **-xhdpi** says "these resources were optimized for XHDPI screens".

> **<u>Note:</u>** older devices will not crash if they encounter qualifiers that were introduced in later versions of Android and will simply ignore them instead.

## 4. Resource Set Rules
> Where things start to get complicated is when you need to use multiple disparate criteria for your resources.

#### *Example*
- Suppose that you have drawable resources  that are `local-dependent`, because they tie into local icongraphy (e.g., roadside traffic signs).
- You may want to have resource sets of drawables tied to ***language***, so you can substitute in ***different images*** for ***different locales***.
- However, you might also want to have these images vary by density, using higher-resolution images on higher-density devices, so the images all come out around the same physical size.
- To do that, you would wind up with directories with multiples resource set qualifiers, such as:
    - res/drawable-ldpi/
    - res/drawable-mdpi/
    - res/drawable-hdpi/
    - res/drawable-xhdpi/
    - res/drawable-en-rGB-ldpi/
    - res/drawable-en-rGB-mdpi/
    - res/drawable-en-rGB-hdpi/
    - res/drawable-en-rGB-xhdpi/
- With the default language being, say, US English, using an American set of icons.\
&nbsp;
- Once you get into these sorts of situations, though, a few rules come into play, such as:   
    - The **configuration options** (e.g., -en) have a **particular order precedence**, and they must appear in the directory name in that order.
    - There can only be **one value** of each configuration option category per directory.

***

    Given that you can have N different definitions of a 
    resource, how does Android choose the one to use?
1. First, Android tosses out ones that are specifically invalid.
    - So, for example, if the language of the device is **-ru**, Android will ignore resource sets that specify other language (e.g., **-zu**).
    - The exceptions to this are density qualifiers and screen size qualifiers.
2. Then, Android chooses the resource set that has the desired resource and has *the most important distinct qualifier*.
   - Here, by **important**, we mean the one that appears left-most in the directory naming rules.
   - And by **distinct**, we mean where no other resource set has the qualifier.
   - If `there is no specific resource set that matches`, Android chooses the **`default set`** - the one that has no suffixes on the directory name (e.g., res/layout/). 

## Scenario #1: Something Simple
- Let's suppose that we have a `main.xml` layout resource in:
   - res/layout-w640dp/
   - res/layout/
- When we call **`setContentView(R.layout.main)`**, Android will choose the main.xml in res/layout-w640dp/ if the device's current width is 640dp or larger.
   - That particular resource is **valid** in that case, and it has the most important distinct qualifier (-w640dp).
- If the device has a smaller current width, though, the `res/layout-w640dp/` resource set **does not qualify**, and so it is ignored.
   - That leaves us with `res/layout/`, so Android uses that main.xml version.

## Scenario #2: Disparate Resource Set Categories
- It is possible, yet bizarre, for you to have a project with main.xml in:
   - res/layout-en/
   - res/layout-w640dp/
   - res/layout/
- In this case, if the device's locale is set to be English, Android will choose `res/layout-en/`, regardless of the orientation of the device.
   - That is because **`-en`** is a more important resource set qualifier - "Language and region" appears higher than does "available width".
- If the device is `not set for English`, though, Android will toss out that resource set, at which point the decision-making process is the same Scenario #1 above.

## Scenario #3: Multiple Qualifiers
- Now, let's envision a project with main.xml in:
   - res/layout-en/
   - res/layout-w640dp-v21/
   - res/layout/
- In this case, language is more important than either screen orientation or Android API level, so the decision making is similar to Scenario #2 above.

## Scenario #4: Multiple Qualifiers, Revisted
- Let's change the resource mix, so now we have a project with main.xml in:
   - res/layout-w640dp-night/
   - res/layout-w640dp-v21/
   - res/layout/
- Here, while -w640dp is the most important resource set qualifier, it is not distinct - we have more than one resource set with -w640dp.
   - Here, we need to check which is the next-most resource set qualifier.
   - In this case, that is **-night**, as night mode is a more important category than is Android API level, and so Android will choose `res/layout-w640dp/night/` if the device is in night mode.
   - Otherwise, it will choose `res/layout-w640dp-v21/` if the device is running API level 21 or higher.
- If the device is (1) `not in night mode` and (2) `is not running API level 21 or higher` - or if the device is (3) `less than 4" wide at present` - Android will go with res/layout/.

## Scenario #5: Screen Density
- Android will ***always accept*** a resource set that contains a screen density, *even if it does not match the density of the device*.
- If there is an **exact density match**, of course, Android used it.
- Otherwise, it will use what it feels is the ***next-best match***, based upon 
  -  How far off it is from the device's actual density.
  - Whether the other density is higher or lower than the device's actual density.
> The reason for this is that for drawable and mimap resources, Android will **`downsample`** or **`upsample`** the image automatically, so the drawable will appear to be the right size, even though you did not provide an image the specific density.

- The catch is two-fold:
    1. Android applies this logic to all resources, not just drawables and mimaps, so even if there is no exact density match, on say, a layout, Android will still choose a resource from another density bucket for the layout.
  2. As a side-bucket of the previous bullet, if you include a density resource set qualifier, Android will ignore any lower-priority resource set qualifiers (unless there are multiple directories with the same density resource set qualifier, in which case the lower-priority qualifiers serve as the "tiebreaker").\
&nbsp;
- So, now let's pretend that our project has main.xml in:
   - res/layout-mdpi/
   - res/layout-nonav/
   - res/layout/
- Android will choose **`res/layout-mdpi`**, even for **`-hdpi`** devices that do not have a "non-touch navigation method".
