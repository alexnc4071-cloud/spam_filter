import keyboard
import pyperclip
import time
import requests
import json
import re

# ================= НАСТРОЙКИ =================
HOTKEY = "ctrl+shift+s"
MODEL_NAME = "gemma2:2b"


# ============================================

def ask_ollama(prompt):
    try:
        data = {
            "model": MODEL_NAME,
            "prompt": prompt,
            "stream": False,
            "options": {"temperature": 0.3, "num_predict": 100}
        }
        response = requests.post("http://localhost:11434/api/generate", json=data, timeout=15)
        if response.status_code == 200:
            result = response.json()
            return result.get("response", "")
        return None
    except requests.exceptions.ConnectionError:
        print("\n❌ ОШИБКА: Ollama не запущен!")
        print("🔧 Найди иконку 🦙 в правом нижнем углу и запусти Ollama")
        return None
    except Exception as e:
        print(f"\n❌ Ошибка: {e}")
        return None


def analyze_spam(text):
    if not text or len(text.strip()) < 3:
        return 0, "НЕ СПАМ", "Слишком короткое сообщение"

    prompt = f"""Ты эксперт по определению спама. Оцени сообщение по правилам.

Верни ТОЛЬКО JSON. Без лишних слов, только JSON:
{{"percent": число 0-100, "verdict": "СПАМ" или "НЕ СПАМ" или "НУЖДАЕТСЯ В ПРОВЕРКЕ", "reason": "короткая причина"}}

Правила:
- 80-100% → СПАМ (реклама, криптовалюта, ссылки, боты, фейки)
- 40-79% → НУЖДАЕТСЯ В ПРОВЕРКЕ
- 0-39% → НЕ СПАМ

Сообщение: {text}
"""

    response = ask_ollama(prompt)
    if response is None:
        return 50, "НУЖДАЕТСЯ В ПРОВЕРКЕ", "Проверь подключение к Ollama"

    try:
        json_match = re.search(r'\{.*\}', response, re.DOTALL)
        if json_match:
            data = json.loads(json_match.group())
            percent = data.get("percent", 50)
            verdict = data.get("verdict", "НУЖДАЕТСЯ В ПРОВЕРКЕ")
            reason = data.get("reason", "—")
            percent = int(percent) if isinstance(percent, (int, float)) else 50
            percent = max(0, min(100, percent))
            return percent, verdict, reason
    except:
        pass
    return 50, "НУЖДАЕТСЯ В ПРОВЕРКЕ", "Ошибка анализа"


def print_result(percent, verdict, reason, text):
    bar_length = 20
    filled = int(bar_length * percent / 100)
    bar = "█" * filled + "░" * (bar_length - filled)

    if verdict == "СПАМ":
        emoji = "🔴"
        color_start = "\033[91m"
    elif verdict == "НЕ СПАМ":
        emoji = "🟢"
        color_start = "\033[92m"
    else:
        emoji = "🟡"
        color_start = "\033[93m"
    color_end = "\033[0m"

    print("\n" + "=" * 60)
    print(f"{color_start}{emoji} РЕЗУЛЬТАТ АНАЛИЗА СПАМА {emoji}{color_end}")
    print("=" * 60)
    print(f"{color_start}{bar} {percent}%{color_end}")
    print(f"\n📊 Вердикт: {color_start}{verdict}{color_end}")
    print(f"📝 Причина: {reason}")
    print(f"💬 Текст: {text[:80]}..." if len(text) > 80 else f"💬 Текст: {text}")
    print("=" * 60)
    print("📋 Результат скопирован в буфер обмена (Ctrl+V)")
    print("=" * 60 + "\n")
    pyperclip.copy(f"{emoji} {percent}% - {verdict}")
    print("\007", end="", flush=True)


def main():
    print("""
╔══════════════════════════════════════════════════════════════════╗
║     🧠   АНАЛИЗ СПАМА С ПОМОЩЬЮ НЕЙРОСЕТИ   🧠                 ║
║     ✅ Абсолютно бесплатно                                       ║
║     ✅ Работает без интернета                                    ║
║     ✅ Твои данные остаются на твоём компьютере                  ║
╚══════════════════════════════════════════════════════════════════╝
    """)

    print("🔍 Проверка подключения к Ollama...")
    try:
        response = requests.get("http://localhost:11434/api/tags", timeout=5)
        if response.status_code == 200:
            print("✅ Ollama работает! Нейросеть готова!\n")
        else:
            print("❌ Ollama не отвечает")
            input("\nНажми Enter для выхода...")
            return
    except:
        print("❌ Ollama не запущен!")
        print("\n🔧 Найди иконку 🦙 в правом нижнем углу и запусти Ollama")
        input("\nНажми Enter для выхода...")
        return

    print("=" * 60)
    print("🚀 ПРОГРАММА ЗАПУЩЕНА!")
    print("=" * 60)
    print(f"\n👉 Как использовать:")
    print(f"   1. Выдели ЛЮБОЙ текст мышкой")
    print(f"   2. Нажми {HOTKEY.upper()}")
    print(f"   3. Посмотри результат")
    print(f"\n❌ Выход: Ctrl+C в этом окне")
    print("=" * 60 + "\n")

    last_text = ""
    last_time = 0

    def on_hotkey():
        nonlocal last_text, last_time
        if time.time() - last_time < 1:
            return
        last_time = time.time()
        try:
            text = pyperclip.paste()
            if not text or len(text.strip()) < 3:
                print("⚠️ Выдели текст мышкой и попробуй снова")
                return
            if text == last_text:
                return
            last_text = text
            print(f"📝 Анализирую: \"{text[:60]}{'...' if len(text) > 60 else ''}\"")
            percent, verdict, reason = analyze_spam(text)
            print_result(percent, verdict, reason, text)
        except Exception as e:
            print(f"❌ Ошибка: {e}")

    keyboard.add_hotkey(HOTKEY, on_hotkey)
    try:
        keyboard.wait()
    except KeyboardInterrupt:
        print("\n\n👋 Программа остановлена")


if __name__ == "__main__":
    main()
