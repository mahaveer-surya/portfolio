```bash
mysite/
├── core/
├── mysite/
├── static/          # source static files
├── media/           # uploaded files (dev)
├── staticfiles/     # collected static (prod)
├── manage.py
```

Note:
```python

STATIC_URL = 'static/'  # this is used for serve the static file and give url with /static/
STATIC_ROOT = BASE_DIR /'static' # this will used to collect static while deployment
STATICFILES_DIRS =[

	'projectname/static'
] #list all static folders look when we run the manage.py

```