##### Video call dialogue/modal is shown when an incoming video call request comes from the Agent. Using these mention resource(s), an integration can change the view according to their design spec 

Close chat dialogue/modal composed of the following resources

- A title text
- And avatar of the requester
- User name if the requester
- Description text view
- An accept button 
- A decline button



**Dialogue/modal Background**

- `ninchat_color_modal_background`

**Title text** . Title of the dialogue. Shown at the top of the dialogue box

- **Text color** Android `color` resource
  - `ninchat_color_modal_title_text`

**Avatar view** An android `drawable` resource

- `ninchat_chat_avatar_left` . Will be set accordingly to the user attribute if available. Otherwise, this default avatar will be shown.

**Username**. User name of the video call requester. It is a simple text element

- **Text color**. Android `color`resource
  - `ninchat_color_modal_title_text`

**Dialogue description text**. A short description of the dialogue. 

- **Text color** Android `color` resource
  - `ninchat_color_modal_title_text`

**Accept button** An android `style` resource. Upon accepting the request, a video call will be initiated from the application.

- `NinchatTheme.Button.Dialog`

**Declined button** An android `style` resource. Upon declined/rejected the request; the requester will be informed and no video call will be initiated.

- `NinchatTheme.Button.Dialog.Close`

