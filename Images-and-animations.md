| Asset name                                 | Related UI control(s)                                        | Notes                                                        |
| :----------------------------------------- | ------------------------------------------------------------ | :----------------------------------------------------------- |
| ninchat_icon_loader                        | Progress indicator icon in queue view.                       |                                                              |
| ninchat_icon_chat_writing_indicator        | User is typing.. Indicator icon in chat bubble               | Should be a [frame animation](https://developer.android.com/guide/topics/resources/animation-resource#Frame). |
| ninchat_chat_background                    | Chat view's background image that gets tiled.                | The drawable **must** be a bitmap image.                     |
| ninchat_chat_primary_button                | Background for the primary buttons.                          |                                                              |
| ninchat_chat_secondary_button              | Background for the secondary buttons.                        |                                                              |
| ninchat_chat_close_button                  | Background for 'close chat' button in top right corner of backlog/chat view. | Belongs to style component  `NinchatTheme.Button.Close.Chat.Top` |
| ninchat_close_button                       | Background for bottom  'close chat' button in backlog/chat view. | Belongs to style component  `NinchatTheme.Button.Close.Chat` |
| ninchat_close_button_width                 | Width of "close chat" in backlog/chat, and titlebar view     | You can use it to made a circle button. Setting a fixed for example 50dp width will make it a circled button |
| ninchat_titlebar_close_button              | Background for 'close chat' button for titlebar              | Belongs to style component  `NinchatTheme.Button.Close.Titlebar` |
| ninchat_icon_chat_close_button             | Close icon in the 'close chat' button in top right corner of backlog/chat view | Belongs to style component  `NinchatTheme.Button.Close.Chat.Top` |
| ninchat_icon_close_button                  | Close icon in the bottom 'close chat' button in backlog/chat view | Belongs to style component  `NinchatTheme.Button.Close.Chat` |
| ninchat_icon_titlebar_close_button         | Close icon in the 'close chat' for titlebar                  | Belongs to style component  `NinchatTheme.Button.Close.Titlebar` |
| ninchat_titlebar_text_placeholder          | Text placeholder background drawable in titlebar                        | Belongs to style component<br />`NinchatTheme.TitlebarPlaceholder` |
| ninchat_titlebar_avatar_placeholder        | Icon/image placeholder drawable in titlebar                  |                                                              |
| ninchat_icon_download                      | Download icon for images and videos.                         |                                                              |
| ninchat_chat_bubble_left                   | Background for left side chat bubble (first message)         | Must be a scalable image, like a [9-patch image](https://developer.android.com/studio/write/draw9patch), as it needs to stretch. |
| ninchat_chat_bubble_left_repeated          | Background for left side chat bubble (serial message)        | Must be a scalable image, like a [9-patch image](https://developer.android.com/studio/write/draw9patch), as it needs to stretch. |
| ninchat_chat_bubble_right                  | Background for right side chat bubble (first message)        | Must be a scalable image, like a [9-patch image](https://developer.android.com/studio/write/draw9patch), as it needs to stretch. |
| ninchat_chat_bubble_right_repeated         | Background for right side chat bubble (serial message)       | Must be a scalable image, like a [9-patch image](https://developer.android.com/studio/write/draw9patch), as it needs to stretch. |
| ninchat_chat_avatar_right                  | Placeholder avatar icon for my messages.                     |                                                              |
| ninchat_chat_avatar_left                   | Placeholder avatar icon for others' messages.                |                                                              |
| ninchat_icon_chat_play_video               | Play icon for videos                                         |                                                              |
| ninchat_icon_textarea_camera               | Icon for initiating a video call                             |                                                              |
| ninchat_icon_textarea_attachment           | Icon for selecting an attachment to be sent                  |                                                              |
| ninchat_textarea_submit_button             | Background for the 'send message' button                     |                                                              |
| ninchat_icon_textarea_submit_button        | Icon for the 'send message' button                           |                                                              |
| ninchat_icon_video_toggle_full             | Icon for the making the video call enter the fullscreen view |                                                              |
| ninchat_icon_video_toggle_normal           | Icon for the making the video call exit the fullscreen view  |                                                              |
| ninchat_icon_video_sound_on                | Icon for the unmuting the audio (remote audio) in video call |                                                              |
| ninchat_icon_video_sound_off               | Icon for the muting the audio (remote audio) in video call   |                                                              |
| ninchat_icon_video_microphone_on           | Icon for the unmuting the microphone (own audio) in video call |                                                              |
| ninchat_icon_video_microphone_off          | Icon for the muting the microphone (own audio) in video call |                                                              |
| ninchat_icon_video_camera_on               | Icon for the sending own video in video call                 |                                                              |
| ninchat_icon_video_camera_off              | Icon for the stop sending own video in video call            |                                                              |
| ninchat_icon_video_hangup                  | Icon for the hanging up the video call                       |                                                              |
| ninchat_icon_rating_positive               | Ratings view positive icon                                   |                                                              |
| ninchat_icon_rating_neutral                | Ratings view neutral icon                                    |                                                              |
| ninchat_icon_rating_negative               | Ratings view negative icon                                   |                                                              |
| ninchat_ui_compose_select_button           | Multichoice select button, unselected                        |                                                              |
| ninchat_ui_compose_select_button_selected  | Multichoice select button, selected                          |                                                              |
| ninchat_ui_compose_select_submit           | Multichoice selection submit button                          |                                                              |
| ninchat_border_with_error                  | Questionnaire input field styling when error occured         |                                                              |
| ninchat_border_with_focus                  | Questionnaire input field styling when field is focused      |                                                              |
| ninchat_border_with_ok                     | Questionnaire input field styling when field input value is a valid value |                                                              |
| ninchat_border_with_unfocus                | Questionnaire input field styling when field input field is not focused |                                                              |
| ninchat_chat_bubble_left_repeated_disabled | Question item background styling where they are disabled or already filled |                                                              |
| ninchat_chat_disable_button                | Questionnaire button element styling when they are disabled  |                                                              |
| ninchat_chat_questionnaire_background      | Form and conversation like questionnaire background styling for each item block |                                                              |
| ninchat_chat_secondary_onclicked_button    | Question previous button styling when they are clicked       |                                                              |
| ninchat_dropdown_border_select             | Questionnaire drop down item border styling when they are selected |                                                              |
| ninchat_dropdown_border_not_selected       | Questionnaire drop down item default border styling or when when they are selected |                                                              |
| ninchat_dropdown_border_with_error         | Questionnaire drop down item border styling when error occured |                                                              |
| ninchat_dropdown_arrow                     | Questionnaire drop down option arrow styling                 |                                                              |
| ninchat_icon_back                          | Questionnaire back button styling                            |                                                              |
| ninchat_icon_next                          | Questionnaire next icon button styling                       |                                                              |
| ninchat_radio_select_button                | Questionnaire radio button syling when it is selected        |                                                              |