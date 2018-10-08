**Immersive** provides a repl command:

```
repl
```

In `repl` mode, you have access to the same context as a command. It means that your helpers are available globally.
See [Enhanced context](Commands#enhanced-context) for more information.

**Immersive** REPL also supports `top-level await` & automatically resolves promises.

## Example
```
matthieu:development > repl
> await db.get(1);
{
  id: 1,
  name: 'John Doe on development',
  status: 'VALIDATED',
  stars: 5
}
>
```

In this example, the `await` keyword is not required as if your command returns a promise it will be automatically resolved.

```
matthieu:development > repl
> db.get(1);
{
  id: 1,
  name: 'John Doe on development',
  status: 'VALIDATED',
  stars: 5
}
>
```



