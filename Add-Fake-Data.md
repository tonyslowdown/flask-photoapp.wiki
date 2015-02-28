In a terminal, go to project base directory, and open an ipython interpreter with the Flask web application context.
```bash
cd flask-photoapp
python manage.py shell
```

While within the ipython shell, enter the following commands to create fake users and fake posts
```python
User.generate_fake(100)
Post.generate_fake(100)
```
You can now see a lot of fake users and fake posts on the site.
