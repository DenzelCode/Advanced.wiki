## Language

We created an automatic language system for those who need to make them apps multilanguage and doesn't want to waste time.

Languages path: `/project/resources/languages/`

### Get data from the current language
```php
use project\Project;

Project::getLanguage()->get("data");
```

### Multidimensional object
en.json
```json
{
    "multidimentional": {
        "object": {
            "here": "Testing"
        }
    }
}
```

```php
use project\Project;

Project::getLanguage()->get("multidimentional.object.here");
```
Output: Testing

### Change browser language
```php
use advanced\components\Language;

$language = new Language("en");

Language::setCurrentLanguage($language);
```

The variable data will be translated into the available languages depending on the language that is set up and the value of it on the different languages files.