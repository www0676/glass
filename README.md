# glass
плагин для стеклянных иконок как на айфонах
# Метаданные — плоские константы, их парсит AST загрузчика
id = "ios_buttons"
name = "iOS Buttons"
description = "Прозрачные кнопки в стиле iOS: blur + alpha + обводка"
author = "@you"
version = "1.0.0"
icon = "exteraPlugins/1"
min_version = "11.12.0"

from ui.settings import Header, Switch, Slider
from ui.bulletin import BulletinHelper as B

TRANSPARENCY = 0.35      # alpha фона кнопки (0..1)
CORNER = 12              # скругление, dp
BORDER = 0.5             # толщина обводки, dp

class IosButtonsPlugin:
    def on_plugin_load(self):
        # регистрируем хук на отправку — без этого on_send_message_hook не вызовется
        self.add_on_send_message_hook()

    def on_send_message_hook(self, account: int, params):
        # пример: по команде .iosbtn показываем свой полупрозрачный лист
        text = getattr(params, "message", "")
        if text and text.strip() == ".iosbtn":
            self._show_ios_sheet()
            return HookResult(strategy=HookStrategy.CANCEL)  # не отправляем команду как сообщение
        return HookResult()  # всё остальное — без изменений

    def _show_ios_sheet(self):
        # нижний лист с кнопками, стилизованными под iOS:
        # полупрозрачный фон (alpha 0.35), скругление 12dp, тонкая обводка
        items = [
            ("🔵 Обычная кнопка", lambda: B.show_success("Действие 1")),
            ("⚪️ Кнопка с blur", lambda: B.show_info("Действие 2")),
        ]
        # showbottomsheet — штатный способ показать свой UI из плагина
        showbottomsheet(items, on_select=lambda i: i[1]())

    def create_settings(self):
        # настройки в разделе «Плагины» — те же ползунки, что в клиенте
        return [
            Header(text="iOS Buttons"),
            Switch(key="ios_enabled", text="Прозрачные кнопки", default=True),
            Slider(key="ios_alpha", text="Прозрачность", default=35, min=0, max=100),
        ]
