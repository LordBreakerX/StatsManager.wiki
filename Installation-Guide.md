This package can be installed directly through Unity's Package Manager using a Git URL.

For additional details, refer to the official Unity documentation:
[[Install a UPM package from a Git URL](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui-giturl.html)](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui-giturl.html)

---

## Prerequisites

This package depends on **UnityEditorUtilities**, which must be installed first.

Install the dependency using the following Git URL:

```text
https://github.com/LordBreakerX/UnityEditorUtilities.git?path=/Packages/com.nathanielh2013.unityeditorutilities
```

---

## Installing the Package

1. Open your Unity project.
2. Navigate to:
   `Window > Package Management > Package Manager`
3. In the Package Manager window, click the **+** button in the top-left corner.
4. Select **Install package from git URL...**
5. Install the dependency package first:

```text
https://github.com/LordBreakerX/UnityEditorUtilities.git?path=/Packages/com.nathanielh2013.unityeditorutilities
```

6. After the dependency has been installed, repeat the process and install the StatsManager package:

```text
https://github.com/LordBreakerX/StatsManager.git?path=/Packages/com.nathanielh2013.lordbreakerxsstatmanager
```

7. Click **Install**.

---

## Updating the Package

To update either package later, open the Package Manager and select **Update** when a newer version is available from the repository.