FWTX Integration for Android
===================================

The following are step-by-step instructions for integrating Truex Engagements into an Android app via FreeWheel.

## Step 1:
Download the latest [FWTXRenderer library][fwtx].

## Step 2:
Add the library to the project.

**File** > **New** > **New Module**

![new module](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-newmodule.jpg?raw=true)
![import dialog](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-import-fwtx.jpg?raw=true)
![browser to module aar](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-import-confirm.jpg?raw=true)


## Step 3

The extension also requires [volley][volley].

The easiest way to include volley is via a new entry under dependencies in the app's `build.gradle`.

```
dependencies {
    ...
    compile 'com.android.volley:volley:1.0.0'
}
```

## Step 4:

Also add the FWTruexRenderer as a dependency of the app.

**Build** > **Edit Libraries and Dependencies**

![dependency](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-edit-dependencies.jpg?raw=true)

![app-dependency](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-module-dep.jpg?raw=true)

![dependency-selection](https://github.com/socialvibe/mobile_integration_doc/blob/wiki-assets/foxnow/foxnow-integration-module-selection.jpg?raw=true)


## Step 5:

Register the FWTXExtension

> In your video player...

```java
import tv.freewheel.extension.ExtensionManager;
import com.truex.freewheel.extensions.TruexExtension;
```

```java
private void init(Activity activity, String providerId) {
  ...
  ExtensionManager.registerExtension("FWTXExtension", TruexExtension.class);
  mFwContext.loadExtension("FWTXExtension");
  ...
}
```

[fwtx]: https://github.com/socialvibe/mobile_integration_doc/releases/download/v2.0.11/FWTruexRenderer.aar
[volley]: https://android.googlesource.com/platform/frameworks/volley
