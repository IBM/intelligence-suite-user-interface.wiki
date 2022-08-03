
UIHub layouts contain certain optional features that can be selectively disabled through the query parameter `disabledLayoutFeatures`. This behaviour may be desired for scenarios where an instance of UIHUb is embedded in an iframe and there would be duplication between the embedded instance and the hosting one. It is important to note, however, that the feature disabling relies on the query parameter and may not be persisted if any links are clicked. The current set of features that can be disabled is as follows:
| Feature | Configuration Flag |
| --- | --- |
| Watson Assistant | _ivAssistantEnabled_ |
| timestamp | _timestampEnabled_ |
| breadcrumb | _breadcrumbEnabled_ |

# Configuration

To disable one or more optional layout features, simply provide the features' configuration flags as a comma-separated list in the value of `disabledLayoutFeatures`. For example:
```
<uihub-url>?disabledLayoutFeatures=ivAssistantEnabled,timestampEnabled
```