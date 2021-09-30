##### Ninchat Titlebar view is shown at the top of the view based on site config setting. We can enable showing titlebar by setting `hideTitlebar`to `false` from the site config. Using these mention resource(s), an integration can change the view according to their design spec

If enabled, titlebar will be shown in

- In queue view
- Pre audience and post audience questionnaire view
- Chat/Backlog view
- Rating view 



A titlebar can consist following view attribute(s)
  - An avatar image. It can be either
    - A placeholder avatar or
    - Agent avatar
  - Agent name text view. It can be either
    - A placeholder text or
    - Agent name text
  - Agent job description. It can be empty or
    - Agent job description
  - Close button
    - A close button


***

**Agent avatar image placeholder** Android `drawable`resource

- `ninchat_titlebar_avatar_placeholder`

**Agent avatar image** The image will be loaded based on current agent avatar in siteconfig. If missing, a default image will be shown which is an android `drawable` resource as the `android:src` element

- `ninchat_chat_avatar_left`

**Agent name placeholder** it uses following `style` resource

- `NinchatTheme.TitlebarPlaceholder` 
- Or we can use part of the style components to change partial view components
  - Background. Android `drawable` resource
    - `ninchat_titlebar_text_placeholder`
  - Color. Andorid `color` resource
    - `ninchat_color_titlebar_placeholder`

**Agent name text**. Will always be `bold`

- Text color. Android `color`resource
  - `ninchat_color_titlebar_agent_info`

**Agent job title**

- Text color. Android `color`resource
  - `ninchat_color_titlebar_agent_info`

**Close button**

- [Close button](https://github.com/somia/ninchat-sdk-android/wiki/Close-buttons#titlebar_close_button)

