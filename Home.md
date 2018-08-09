## twig-apprentice wiki

Today in my apprentice class we are learning all about Twig, a Symfony based front-end language used in Drupal.
Examples of printing out a variables in Twig: {{ label }}
**Twig Variable Attributes** 
<h2 class="{{ configuration.label_display }}" >
**Twig Attribute** 
Function "{{attribute(configuration, 'status-foo') }}">
**Twig Global Variables ** 
_self, _context, _charset
**Twig Setting Variables** 
i.e. {% set foo = 'foo' %}
**Twig Filters **
separated by |, examples: |trim, 