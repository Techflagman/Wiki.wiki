### Структура вихідних файлів в проекті
        config/
              babel.config.json
              webpack.config.js
        assets/
               fonts/
               imgs/
               js/               
                  components/     
                  index.js
               scss/
                    blocks/
                    components/
                    _functions.scss
                    _layout.scss
                    _mixins.scss
                    _reset.scss
                     _typography.scss
                    _variables.scss
                    style.scss
               main.js
        package-lock.json
        package.json
        webpack.config.js

### Принципи написання коду по методології БЕМ
* Застосування БЕМ структури неймингу в проекті
* Перевикористання БЕМ блоків в проекті
* Виключення повтореня коду в проекті 

### Присвоєння кожній БЕМ сутності свого завдання:
* Зовнішній вигляд (background, color),
* Розміри (width, height, margin, padding),
* Позиціонування (position, float, text-align),
* Стан (on, of, show, hide),

### Cтруктурні елементи БЕМ та їх позначення( - Блок __ Елемент -- Модифікатор)
* Блок - Незалежна, самодостатня частина сторінки `block-name`
* Елемент - частина блоку, викоритання поза своїм блоком - недопустиме `block-name__element-name`
* Модифікатор - змінює зовнішній вигляд, розмір, стан блоку або елемента `block-name--modifier-name`

       Сторінка буде складатися з незалежних блоків. Імена селекторів будуть завжди унікальними при будь яких комбінаціях



