* Close button in backlog / chat view after chat ended
* <a name="in_queue_close_button"></a> Close button in in-queueing view
  * It is using the following style. We can extend or override the following style component and have our custom view. It is an android style resource. _It also shares the same resource with the close button in chat view_
    - `NinchatTheme.Button.Close.Chat`
  * Or we can use part of the style components to change partial view components
    - **Background**. Android `drawable` resource
      - `ninchat_close_button`
    - **Text color**. Android color resource
      - `ninchat_color_close_button`
    - **Close(x) icon**. Android `drawable` resource
      - `ninchat_icon_close_button`
    - **Height of the button**. Android `dimen` resource
      - `ninchat_close_button_height`

- <a name="titlebar_close_button"></a> Close button in titlebar
  - It is using the following style. We can extend or override the following style component and have our custom view. It is an android style resource. _It also shares the same resource with the close button in chat view_
    - `NinchatTheme.Button.Close.Titlebar`
  - Or we can use part of the style components to change partial view components
    - **Background**. Android `drawable` resource
      - `ninchat_titlebar_close_button`
    - **Text color**. Android color resource
      - `ninchat_color_titlebar_close_button`
    - **Close(x) icon**. Android `drawable` resource
      - `ninchat_icon_titlebar_close_button`
- <a name="topright_corner_close_button"></a> "Close chat" button in top right corner
  - It is using the following style. We can extend or override the following style component and have our custom view. It is an android style resource. _It also shares the same resource with the close button in chat view_
    - `NinchatTheme.Button.Close.Chat.Top`
  - Or we can use part of the style components to change partial view components
    - **Background**. Android `drawable` resource
      - `ninchat_chat_close_button`
    - **Text color**. Android color resource
      - `ninchat_color_chat_close_button`
    - **Close(x) icon**. Android `drawable` resource
      - `ninchat_icon_chat_close_button`

