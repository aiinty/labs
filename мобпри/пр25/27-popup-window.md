# Лабораторная работа №27

## Работа с классом PopupWindow: создание всплывающих подсказок и контекстных окон

### Основные правила

1. Не бойтесь **задавать любые** вопросы.
2. Если хотите сделать что-то свое, то **предлагайте** - будем думать.
3. Советую читать текст, тут написано много **полезного**.

### О чем лабораторная?

На предыдущих занятиях мы работали с `AlertDialog`, который появляется в центре экрана и обычно содержит заголовок, сообщение и кнопки.

Однако часто нужно показать небольшое всплывающее окошко **рядом с конкретным элементом** - например, подсказку при долгом нажатии на кнопку или мини-меню возле иконки. Для таких задач `AlertDialog` подходит плохо: он всегда в центре и не даёт управлять своим положением.

В этой работе мы познакомимся с классом **`PopupWindow`** - лёгким всплывающим контейнером, который можно прикрепить к любому элементу интерфейса и разместить где угодно.

---

## 1. Теоретическая часть

### Чем `PopupWindow` отличается от `AlertDialog`

| | `AlertDialog` | `PopupWindow` |
| --- | --- | --- |
| Позиция | Всегда по центру экрана | Можно указать в любом месте, «привязать» к кнопке |
| Внешний вид | Стандартный системный стиль | Полностью настраиваемый - вы создаёте свой макет |
| Затемнение фона | Есть | Нет |
| «Серьёзность» | Для важных сообщений и подтверждений | Для подсказок, небольших меню, быстрых действий |

### Как создать `PopupWindow`

Через конструктор с параметрами:

```java
View popupView = LayoutInflater.from(this).inflate(R.layout.popup_layout, null);

PopupWindow popupWindow = new PopupWindow(
    popupView,                         // макет, который будет внутри
    ViewGroup.LayoutParams.WRAP_CONTENT, // ширина
    ViewGroup.LayoutParams.WRAP_CONTENT, // высота
    true                                 // focusable
);
```

**`PopupWindow` *обязательно* должен получить ширину и высоту перед показом, иначе он не появится.**

### Важные настройки

| Метод | Зачем нужен |
| --- | --- |
| `setOutsideTouchable(true)` | Позволяет закрыть окошко нажатием мимо него |
| `setFocusable(true)` | Позволяет `PopupWindow` забирать фокус (нужно, чтобы работала кнопка "Назад") |
| `setBackgroundDrawable(...)` | Задаёт фон. **ВАЖНО:** без фона нажатие "мимо" может не срабатывать!! |

### Как показать `PopupWindow`

Есть два основных метода показа.

**`showAsDropDown(View anchor)`** - "прикрепить" окошко к элементу (обычно снизу от него):

```java
popupWindow.showAsDropDown(button);
```

Можно добавить смещение:

```java
popupWindow.showAsDropDown(button, 0, -button.getHeight()); // над кнопкой
```

**`showAtLocation(View parent, int gravity, int x, int y)`** - показать в произвольной точке экрана:

```java
popupWindow.showAtLocation(rootLayout, Gravity.BOTTOM, 0, 0); // внизу экрана
```

### Как закрыть `PopupWindow`

```java
popupWindow.dismiss();
```

Если пользователь нажал «мимо» и `outsideTouchable` включён, `PopupWindow` закроется сам. Но если вы хотите выполнить какое-то действие при закрытии (например, вернуть яркость экрана), используйте слушатель:

```java
popupWindow.setOnDismissListener(() -> {
    // что сделать, когда окошко закрылось
});
```

---

## 2. Практическая часть.

Создадим приложение, в котором при **долгом нажатии** на кнопку появляется небольшое всплывающее окошко с подсказкой.

### Шаг 1. Подготовьте экран

Создайте новый проект. В `activity_main.xml` разместите:

- `Button` с текстом "Нажми"
- `TextView` для отображения информации ("Подсказка ещё не показана")

### Шаг 2. Создайте макет для всплывающего окошка

В папке `res/layout/` создайте новый файл, например `popup_hint.xml`. Это будет содержимое нашего `PopupWindow`.

Разместите внутри `LinearLayout` (вертикальный) с `TextView`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#FFFFFF"
    android:orientation="vertical"
    android:padding="12dp">

    <TextView
        android:id="@+id/tvPopupText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Это всплывающая подсказка!"
        android:textColor="#000000"
        android:textSize="16sp" />

</LinearLayout>
```

Фон `#FFFFFF` (белый) нужен **ОБЯЗАТЕЛЬНО**: без фона `PopupWindow` может вести себя непредсказуемо.

### Шаг 3. Подготовьте `PopupWindow` в `MainActivity`

В `MainActivity` объявите поле:

```java
private PopupWindow popupWindow;
```

В `onCreate()` после `setContentView()` создайте "заготовку" окошка [как вот тут.](#как-создать-popupwindow)

Вызовите у него такие методы:

```java
popupWindow.setOutsideTouchable(true); // чтобы нажатие мимо закрывало их
popupWindow.setBackgroundDrawable(new ColorDrawable(Color.WHITE)); // обязательно задаем фон
```

### Шаг 4. Покажите подсказку при долгом нажатии

Найдите кнопку и установите **обработчик долгого нажатия** (`setOnLongClickListener`), а не обычного:

```java
if (!popupWindow.isShowing()) {
    popupWindow.showAsDropDown(v);
    tvInfo.setText("Подсказка показана");
}
return true; // return важен!! Иначе система может обработать нажатие ещё раз
```

`return true` означает: "я обработал это долгое нажатие, не передавай его дальше".

### Шаг 5. Добавьте кнопку внутри `PopupWindow`

Сделаем подсказку интерактивной: добавьте в в `popup_hint.xml` кнопку "Понятно".

В `onCreate()` после создания `popupWindow` найдите эту кнопку **внутри `popupView`** и установите обработчик:

```java
popupView.findViewById(R.id.btnClosePopup).setOnClickListener(v2 -> {
    popupWindow.dismiss();
    tvInfo.setText("Прочитано");
});
```

> **Важно:** `findViewById` нужно вызывать у `popupView`, иначе кнопка не найдётся.

---

## 3. Самостоятельное задание

1. **Подсказка с другим текстом.** Измените текст в `popup_hint.xml` на любой свой. Например, "Здесь могла быть ваша реклама"
2. **Подсказка при обычном нажатии.** Сделайте второй `Button` и показывайте `PopupWindow` по **обычному** нажатию (`setOnClickListener`), а не по долгому.
3. **Счётчик показов подсказки.** Заведите в `MainActivity` целочисленную переменную, например:
   ```java
   private int showCount = 0;
   ```

   Каждый раз, когда `PopupWindow` показывается, увеличивайте её на 1 и выводите в `TextView` на главном экране примерно такой текст: **«Подсказка показана 3 раза»**.

---

## Требования

1. Создан `PopupWindow` с собственным макетом
2. `PopupWindow` показывается по долгому нажатию на кнопку
3. `PopupWindow` закрывается при нажатии мимо него
4. Внутри `PopupWindow` есть хотя бы одна интерактивная кнопка, которая выполняет действие (например, закрывает окошко)
5. Результат взаимодействия с `PopupWindow` отображается на главном экране
6. Приложение не завершается аварийно при многократном открытии/закрытии окошка

---

## Дополнительно (по желанию)

1. **Показ `PopupWindow` внизу экрана.** Иногда подсказка не привязана к конкретному элементу, а должна появиться, например, внизу экрана. Для этого используйте `showAtLocation()`.
2. **Контекстное меню (`PopupMenu`)** Добавьте кнопку «Показать меню» и покажите по её нажатию `PopupMenu` с тремя любыми пунктами. При выборе пункта выводите его название в `TextView`. Например:

    ```java
    PopupMenu popupMenu = new PopupMenu(this, anchorButton);
    popupMenu.getMenu().add("Пункт 1");
    popupMenu.getMenu().add("Пункт 2");
    popupMenu.getMenu().add("Пункт 3");

    popupMenu.setOnMenuItemClickListener(item -> {
        tvInfo.setText("Выбрано: " + item.getTitle());
        return true;
    });

    popupMenu.show();
    ```
