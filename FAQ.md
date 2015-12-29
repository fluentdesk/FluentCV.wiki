# Themes

- **How can I use a theme?**
  - Option 1 ([Built-in Themes](https://github.com/fluentdesk/fluent-themes)): Available built-in themes are modern, compact, awesome, minimist, or positive.
  - Option 2 (Custom Themes): Although the README.md states you can use custom themes with `hackmyresume build resume.json -t ~/foo/bar/my-custom-theme/`, currently this throws and error.
    - Workaround: Use [resume-cli](https://github.com/jsonresume/resume-cli) to build the `resume.json` leveraging their larger set of themes. 

      Example: `resume export resume.html -t slick`.

      If you try to `resume export resume.pdf -t slick`, resume-cli seems to generate a corrupt PDF.

      - Workaround: Download [WKHTMLTOPDF](http://wkhtmltopdf.org/) then `wkhtmltopdf resume.html resume.pdf`.

  - This issue should be resolved by version 1.3.
# Errors