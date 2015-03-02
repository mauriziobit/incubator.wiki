## Link comuni

Come costruire le URL di uso più comune per le app di Mezzanine e Cartridge.

### mezzanine.accounts

```

{% url 'login' %}

{% url 'logout' %}

{% url 'account_redirect' %}
```


### cartridge.shop

```

{% url 'shop_cart' %}

{% url 'page' 'shop' %}

```


## Link a una Page

Per valorizzare correttamente un `href` in modo che tenga conto - ad esempio - della lingua corrente occorre usare il tag `url`:

```

{% url 'page' '<slug della Page>' %}

```

Ad esempio:

```

{% url 'page' 'care-for-details' %}

```

Un esempio completo di markup:

```html

<a href="{% url 'page' 'care-for-details' %}" 
   data-hover="02/care for details" 
   class="animsition-link">02/care for details</a>

```

### Ulteriori dettagli

#### Views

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

#### try_url

Mezzanine offre il tag [`try_url`](http://mezzanine.jupo.org/docs/packages.html#mezzanine.core.templatetags.mezzanine_tags.try_url), una variante del tag `url` di Django.


## Blog

```
BLOG_SLUG='news'
```

### urls.py

```
{% url 'blog_post_list' %}
```


