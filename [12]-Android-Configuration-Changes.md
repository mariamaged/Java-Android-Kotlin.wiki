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