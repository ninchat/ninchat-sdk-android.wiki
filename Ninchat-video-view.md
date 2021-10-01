##### Ninchat video view is where the real-time video of the user(s) is shown.  Using these mention resource(s), an integration can change the view according to their design spec 

##### Video view main.

Here the video of the remote participant will be shown.

- It has a full width and fixed height. We can only change the height of this view
  - `ninchat_chat_activity_video_view_height`  Android `dimen` resource

##### Video view mini.

Here the video of the local participant ( own video ) will be shown.

- Width
  - `ninchat_chat_activity_pip_video_width` Android `dimen` resource
- Height
  - `ninchat_chat_activity_pip_video_height` Android `dimen` resource

##### Toggle Buttons

- ###### Toggle full screen video view. 

  -  An image resource that use android `drawable` resource as `android:src`
     - `ninchat_icon_video_toggle_full`

- ###### Toggle Audio view

  - An image resource that use android `drawable` resource as `android:src`
    - `ninchat_icon_video_sound_on`

- ###### Toggle microphone view

  - An image resource that use android `drawable` resource as `android:src`
    - `ninchat_icon_video_microphone_on`

- ###### Toggle camera view

  - An image resource that use android `drawable` resource as `android:src`
    - `ninchat_icon_video_camera_on`

##### Hangup button

- An image resource that use android `drawable` resource as `android:src`
  - `ninchat_icon_video_hangup`

##### Start video chat

- An image resource that use android `drawable` resource as `android:src`
  - `ninchat_icon_textarea_camera`

##### Attach file(s)

- An image resource that use android `drawable` resource as `android:src`
  - `ninchat_icon_textarea_attachment`

##### Send message button

- Image/icon button . Will show if enabled from siteconfig

  - `ninchat_icon_textarea_submit_button`

- Text button . Default. Only shows when image/icon button is not set

  - [Send button](https://github.com/somia/ninchat-sdk-android/wiki/Send-message-button)

##### Agent name

- Shows the current agent name.
  - **Text color**. And android `color`resource
    - `ninchat_color_chat_name`

##### Agent message timestamp

- Shows the message time. 
  - **Text color**. And android `color`resource
    - `ninchat_color_chat_timestamp`

##### User name

- Shows the current user
  - **Text color**. And android `color`resource
    - `ninchat_color_chat_name`

##### User message timestamps

- Shows the message time. 
  - **Text color**. And android `color`resource
    - `ninchat_color_chat_timestamp`

##### Chat bubble. 

Must be a scalable image, like a [9-patch image,](https://developer.android.com/studio/write/draw9patch) as it needs to stretch.

- Left / Agent. Android `drawable` resource
  - `ninchat_chat_bubble_left` 
- Right / User. Android `drawable` resource
  - `ninchat_chat_bubble_right`

##### Chat bubble repeated.

Must be a scalable image, like a [9-patch image](https://developer.android.com/studio/write/draw9patch), as it needs to stretch.

- Left / Agent.  Android `drawable` resource
  - `ninchat_chat_bubble_left_repeated`
- Right / User
  - `ninchat_chat_bubble_right_repeated`

