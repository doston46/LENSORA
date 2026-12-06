# LENSORA
See more. Know more
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.screenmanager import ScreenManager, Screen
from kivy.core.window import Window

Window.clearcolor = (0.96, 0.97, 0.99, 1)


class LensoraApp(App):
    def build(self):
        manager = ScreenManager()
        manager.add_widget(self.home_screen())
        return manager

    def home_screen(self):
        screen = Screen(name="home")

        root = BoxLayout(
            orientation="vertical",
            padding=24,
            spacing=18
        )

        root.add_widget(Label(
            text="[b]LENSORA[/b]",
            markup=True,
            font_size="38sp",
            color=(0.12, 0.22, 0.38, 1),
            size_hint_y=0.2
        ))

        root.add_widget(Label(
            text="See more. Know more.",
            font_size="17sp",
            color=(0.35, 0.43, 0.55, 1),
            size_hint_y=0.1
        ))

        root.add_widget(Label(
            text="Твой интеллектуальный\nвизуальный помощник",
            font_size="22sp",
            color=(0.15, 0.25, 0.4, 1)
        ))

        button = Button(
            text="НАЧАТЬ",
            font_size="19sp",
            bold=True,
            size_hint_y=0.15,
            background_normal="",
            background_color=(0.18, 0.48, 0.85, 1)
        )

        button.bind(on_press=self.start_message)
        root.add_widget(button)

        screen.add_widget(root)
        return screen

    def start_message(self, instance):
        instance.text = "СКОРО ЗДЕСЬ БУДЕТ КАМЕРА!"


if __name__ == "__main__":
    LensoraApp().run()
  
