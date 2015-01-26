# Mezzanine

## Link a una Page

Per valorizzare correttamente un `href` in modo che tenga conto - ad esempio - della lingua corrente occorre usare il tag `url`:

```html

{% url 'page' 'care-for-details' %}

```

Un esempio completo:


```html

<a href="{% url 'page' 'care-for-details' %}" 
   data-hover="02/care for details" 
   class="animsition-link">02/care for details</a>

```

### Ulteriori dettagli

Nella configurazione di Mezzanine la view della Page è configurata in questo modo:

```python

# Page patterns.
urlpatterns = patterns("mezzanine.pages.views",
    url("^admin_page_ordering/$", "admin_page_ordering",
        name="admin_page_ordering"),
        
    url("^(?P<slug>.*)%s$" % ("/" if settings.APPEND_SLASH else ""),
        "page", name="page"),
)
 
```


http://mezzanine.jupo.org/docs/packages.html#mezzanine.core.templatetags.mezzanine_tags.try_url