### Set Up Eclipse
To use the rest2mobile Android SDK in Eclipse, set up the SDK as a library project:

1. Select **File > Import** from the menu bar, then select **Android > Existing Android Code Into Workspace**.
2. Click **Next**, then click **Browse** to search for rest2mobile Android SDK folder.
3. Navigate to the folder where you downloaded the rest2mobile Android SDK, usually
   <code>r2m-sdk-android/</code>. Select the <code>magnetlib-1.0.0</code> folder and click **Finish**. 
   This adds a new project called **magnetlib-1.0.0**.
4. In the **Package Explorer** view, right-click the **magnetlib-1.0.0** project folder, choose 
   **Properties**, select **Android** from the left pane, then in the right pane under **Library**, ensure that
   **Is Library** is checked. Click **OK** to finish.
5. In the **Package Explorer** view, right-click your project, choose **Properties**, select **Android** from
   the left pane, then in the right pane under **Library**, click **Add**.
6. Select *magnetlib-1.0.0*, click **OK** to accept the added library, then click **OK** again to close 
   the **Properties** dialog.
7. Then generate the Android code for your REST services using the [r2m command tool](https://github.com/magnetsystems/r2m-cli) and copy the directory of the generated package in the <code>src</code> folder. 
