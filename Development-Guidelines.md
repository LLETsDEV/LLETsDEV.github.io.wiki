# Código

## Formato da mensagem de commit
Usa-se o formato de _Conventional Commits_ para todas as alterações no repositório de origem. Se se enviar um PR, esta não será aprovada até que todos os commits atendam ao formato. Este formato incorpora informações semânticas em cada _commit_ que é usado para gerar notas de lançamento automaticamente.

O formato Convencional de Commits é o seguinte:

``` 
<type>([optional scope]): <description>

[optional body]

[optional footer(s)] 
```

### Type

Only certain types are permitted, with the most common being:

* fix: a commit that fixes a bug.
* feat: a commit that adds new functionality.
* docs: a commit that adds or improves documentation.
* test: a commit that adds unit tests.
* perf: a commit that improves performance, without functional changes.
* chore: a catch-all type for any other commits. For instance, if you're implementing a single feature and it makes sense to divide the work into multiple commits, you should mark one commit as feat and the rest as chore.

### Scope

The scope optionally provides extra context. If you're fixing a `ListView` bug, for example, you might use `fix(listview)`.

One scope with special meaning is `reg`, short for regression. This is used for fixes for bugs that weren't present in the most recent stable release.

## Examples

### A commit fixing a bug
``` 
fix(webview): Fixed video display in WebView on Android: the control was forced to use software rendering.

This feature is now opt-in instead.
```

### A commit adding a new feature
``` 
feat(imageBrush): [iOS][macOS] Add support of WriteableBitmap
```

### A commit with no special meaning
``` 
chore: Fix XAML parsing sample
```




