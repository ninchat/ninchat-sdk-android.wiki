##### Close chat dialogue/modal is shown when we try to exit/close an active chat session from chat view. Using these mention resource(s), an integration can change the view according to their design spec 

Close chat dialogue/modal composed of following resources

- A title text
- Description text view
- A close button - that will close the active that and will take the user to the next view
- And, and continue button to let the user stay in the chat view



**Dialogue/modal Background**

- `ninchat_color_modal_background`

**Title text** . Title of the dialogue. Shown at the top of the dialogue box

- **Text color** Android `color` resource
  - `ninchat_color_modal_title_text`

**Dialogue description text**. A short description about the dialogue. 

- **Text color** Android `color` resource
  - `ninchat_color_modal_title_text`

**Close chat button** An android `style` resource

- `NinchatTheme.Button.Dialog`

**Continue to chat button** An android `style` resource

- `NinchatTheme.Button.Dialog.Close`