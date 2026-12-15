# Учебни материали за 4. клас

Публични упражнения, диктовки и готови аудиозаписи. В хранилището не се качват резултати, снимки на ученици, пароли или настройки.

## Как се обновява комплектът

* Редактирайте UTF-8 файла `curriculum.json`. Запазвайте съществуващите идентификатори на темите и задачите. За нова задача използвайте нов идентификатор. В `special` включете поне 20 различни задачи на тест. За нов срок добавете комплект във формат 1 в `terms`.
* При промяна на запис използвайте ново име от вида `bg-7-1.mp3`. Запишете контролната сума SHA-256 и началото и края на целия прочит и на всяка част в секунди в `audio`. Всеки текст има три гласа. От комплект 4 нататък и трите са мъжки. Първият отрязък в `cues` е целият текст. Следват две части за всяко изречение в реда на диктуване.
* Полето `writeSeconds` определя продължителността на целия етап „Пиши“ при бързо темпо. От комплект 4 нататък тя е половината от предишната продължителност при стандартните настройки. В `weights` запишете по едно положително цяло число за всяка половина на изречение. Приложението разпределя оставащото време за писане според тези тегла. Записите са самостоятелни и работят и без връзка с мрежата.
* Проверете условието отделно от ключа. Подредбата на вариантите за избор е случайна. Никога не извличайте от нея реда на стъпки, посоки или звена във верига. При празно поле попълнете верния отговор в условието, проверете получения смисъл и го сравнете с обяснението. При хранителните вериги стрелката сочи от храната към животното, което я изяжда.
* Проверете всеки друг предложен отговор срещу цялото условие. Ако повече от един е верен, уточнете контекста. При свободен текст с автоматично оценяване използвайте изречение, което изключва други верни думи. При задачи със схеми проверете задачата и след разбъркване на отговорите.
* Увеличете `version` в `latest.json`. Въведете в `sha256` сумата на точните байтове на `curriculum.json`. PowerShell командата е `(Get-FileHash .\curriculum.json -Algorithm SHA256).Hash.ToLower()`. Запазете LF за край на редовете. Публикувайте всички промени заедно в main.
* Приложението проверява данните и продължава с предишното съдържание при непълна актуализация. Не добавяйте изпълним код.

## Синтезиран български говор

Модел bgmtts3, Mony Dochev. Лиценз на модела

MIT License

Copyright (c) 2026 Mony Dochev

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
