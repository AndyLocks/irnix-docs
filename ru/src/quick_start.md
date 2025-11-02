# Быстрый старт

Создайте директорию `object` в директории `~/.local/share/irnix` и создайте в ней файл `method`:

```
~/.local/share/irnix
└── object
    └── method
```

Содержимое файла `method`:

```bash
#!/bin/bash

echo "Hello $1"
```

Выдайте права для исполнения файла `method`:

```bash
chmod +x ~/.local/share/irnix/object/method
```

Вызовите метод:

```bash
irnix e object.method -- World!
```

Вывод:

```
Hello World!
```
