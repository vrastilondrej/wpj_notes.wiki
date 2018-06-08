
### Vypíše strom pro produkty v menu

```django
  <!-- bwnaradi.cz menu.html -->    
{% if node == menuItem or node.absolute_url in menuItem.absolute_url %}
               {% with rootMenu=menuItem|get_root:1 %}
                  {% if rootMenu.url == "sortiment" %}
                  {% load mptt_tags %}
                     <ul>
                        {% recursetree products.get_descendants %}
                        <li><a href="{{ node.get_absolute_url }}" class="{%if node == products or node.get_absolute_url in product.get_absolute_url %}selected{%endif%}">{{node.title}}</a></li>
                        {% if node.get_descendant_count > 0 %}
                        {% if node == products or node.get_absolute_url in product.get_absolute_url %}
                        <ul>
                           {{ children }}
                        </ul>
                        {% endif %} 
                        {% endif %} 
                        {% endrecursetree %}
                        <li><a href="/objednavka">Objednávka</a></li>
                     </ul>
                  {% endif %}
               {% endwith %} 
	            {% endif %}
```