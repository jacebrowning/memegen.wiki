```
GET https://api.memegen.link/templates/

[
    {
        'name': "Bad Luck Brian",
        'base_url': "https://api.memegen.link/templates/blb/",
        'icon_url': "https://api.memegen.link/templates/blb/_/_.jpg?watermark=none",
        'styles': [
            'otherstyle',
        ]
    },
    ...
]
```

```
GET https://api.memegen.link/fonts/

[
    {
        'name': "impact",
    },
    ...
]
```

```
POST https://api.memegen.link/templates/blb/
    body: {
        'top': "my top",
        'bottom "my bottom"'
        'font': "impact",
        ‘style’: "otherstyle",
    },

{
    'image_url': "https://api.memegen.link/blb/my_top/my_bottom.jpg?alt=otherstyle&font=impact"
    'masked_image_url': "https://api.memegen.link/_laksdjflaksdjflaskdjflasdkfj.jpg?&font=impact"
}
```