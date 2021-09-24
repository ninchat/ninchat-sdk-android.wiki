

* Close button in backlog / chat view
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