from datetime import datetime
import random

def new_things_every_day_20():
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    tip = random.choice([
        "Keep the streak alive — code daily!",
        "Small steps every day lead to big progress.",
        "Each commit is a step toward mastery.",
        "Consistency beats intensity.",
        "Daily coding builds lifelong skills."
    ])
    print(f"[#20] {tip} — {now}")

if __name__ == "__main__":
    new_things_every_day_20()
