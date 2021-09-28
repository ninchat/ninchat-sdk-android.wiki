##### Ninchat review/rating view is shown to collect user review feedback( ratings ) after chat/conversation ends. Using these mention resource(s), an integration can change the view according to their design spec 

*Rating view is divided into two parts.* 

* *Upper part contains review title, and a feedback text+image view .*
* *Bottom part contains a rating info text and an option to skip rating view*



- Upper part of the view

  - **Bot view**. Shared common SDK bot view
    - [Bot view](https://github.com/somia/ninchat-sdk-android/wiki/Bot-view)

  - **Background color**. Background of the upper part. Android `color` resource
    - `ninchat_color_background_top`
  - **Review title text color**. Android `color` resource
    - ninchat_color_text_top
  - **Rating views icons**
    - Poor
      - Content description. Android `string` resource
        - `ninchat_review_sad`
      - Icon. Android `drawable` resource
        - `ninchat_icon_rating_negative`
      - Text color. Android `color` resource
        - `ninchat_color_rating_negative_text`
    - Okey
      - Content description. Android `string` resource
        - `ninchat_review_neutral`
      - Icon. Android `drawable` resource
        - `ninchat_icon_rating_neutral`
      - Text color. Android `color` resource
        - `ninchat_color_rating_neutral_text`
    - Okey
      - Content description. Android `string` resource
        - `ninchat_review_positive`
      - Icon. Android `drawable` resource
        - `ninchat_icon_rating_positive`
      - Text color. Android `color` resource
        - `ninchat_color_rating_positive_text`

- Bottom part

  - Rating info text
    - **Text color** Android `color` resource
      - `ninchat_color_text_bottom`
  - Skip rating view
    - **Text color** Android `color` resource
      - `ninchat_color_link`

  