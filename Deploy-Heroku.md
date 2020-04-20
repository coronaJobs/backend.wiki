Se usa: 
- Dockerfile.web: app
- Dockerfile.release: comando que se ejecuta al momento del releae (migraciones por ahora)

- Con app creada, base de datos creada en heroku-postgres y variables de entorno configuradas en heroku:

```
heroku login

sudo heroku container:login

sudo heroku container:push web release --recursive --app=corona-jobs

sudo heroku container:release web release --app=corona-jobs
```