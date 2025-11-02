# Именные пространства (namespaces)

Namespace это некая директория, с которой начинается именования остальных объектов, и все содержимое этой директории **Irnix** будет воспринимать, как объекты, методы и контракты. По умолчанию это директория `~/.local/share/irnix`, но ее можно **изменить**, путем изменения переменной окружения `IRNIX_NAMESPACE` или напрямую используя флаг `-n` (`--namespace`):

```bash
IRNIX_NAMESPACE=dir irnix e object.method -- World!
irnix e -n dir object.method -- World!
```

**Irnix** соблюдает следующую иерархию:

1. `-n`
2. `IRNIX_NAMESPACE`
3. `~/.local/share/irnix`

Это означает, что в этом случае:

```bash
IRNIX_NAMESPACE=dir1 irnix -n dir2 e object.method -- World!
```

**Irnix** выберет `dir2` в качестве namespace.
