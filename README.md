# Creating the venv in the first place

_while in the root directory_

```sh
python -m venv venv_project_name
```

+ `venv_project_name` is typically called `env`

# Activating and deactivating env

## Activating
_While at root directory_
```sh
env\scripts\activate
```

After this you should see a `(env)` marker in your terminal
to know its working

## Deactivating
_While at root directory_

```
deactivate
```

# Package handling

## Listing pip packages

```sh
pip list
```

## saving package list into requirements.txt
```sh
pip freeze > requirements.txt
```

## installing packages via requirements.txt
```sh
pip install -r requirements.txt
```


