import tkinter as tk
import random
import math

W, H = 620, 320
BG = "#100817"

lyrics = [
    ("haii ciaaa... 💗", 0.09, 2.0),
    ("bolehkah aku jujur?", 0.08, 2.2),
    ("aku punya satu rasa...", 0.08, 2.0),
    ("yang selalu tumbuh untukmu", 0.07, 2.5),
    ("aku suka senyummuuu", 0.09, 2.3),
    ("aku suka caramu tertawa", 0.08, 2.5),
    ("entah sejak kapan...", 0.09, 2.0),
    ("hatiku memilih dirimuu", 0.10, 2.8),
    ("kalau boleh aku berharap", 0.08, 2.3),
    ("jadilah rumah untuk hatiku", 0.08, 2.7),
    ("i think i'm falling for you", 0.08, 2.8),
    ("I LOVE YOU MARCYA! 💗", 0.11, 3.5),
]

root = tk.Tk()
root.title("For Marcya 💗")
root.configure(bg=BG)
root.resizable(False, False)

sw, sh = root.winfo_screenwidth(), root.winfo_screenheight()
root.geometry(f"{W}x{H}+{(sw-W)//2}+{(sh-H)//2}")

canvas = tk.Canvas(
    root, width=W, height=H,
    bg=BG, highlightthickness=0
)
canvas.pack()

label = tk.Label(
    root,
    text="",
    font=("Helvetica", 22, "bold"),
    fg="#FFB6D9",
    bg=BG,
    wraplength=W-80,
    justify="center"
)
label.place(relx=0.5, rely=0.5, anchor="center")

# ---------------- LOVE PARTICLES ----------------

particles = []

LOVE_OBJECTS = [
    "💗", "💕", "💖", "♡",
    "🌸", "🌷", "✨", "🦋", "💌"
]

def create_particles(num=85):
    for _ in range(num):
        x = random.randint(0, W)
        y = random.randint(-H, H)

        kind = random.choices(
            ["heart", "flower", "sparkle", "butterfly"],
            weights=[40, 20, 25, 15]
        )[0]

        if kind == "heart":
            symbol = random.choice(["💗", "💕", "♡", "💖"])
            size = random.randint(9, 17)
            speed = random.uniform(0.8, 2.0)

        elif kind == "flower":
            symbol = random.choice(["🌸", "🌷", "🌼"])
            size = random.randint(9, 15)
            speed = random.uniform(0.5, 1.3)

        elif kind == "sparkle":
            symbol = random.choice(["✦", "✧", "✨"])
            size = random.randint(9, 15)
            speed = random.uniform(0.4, 1.1)

        else:
            symbol = "🦋"
            size = random.randint(11, 16)
            speed = random.uniform(0.6, 1.3)

        item = canvas.create_text(
            x, y,
            text=symbol,
            font=("Helvetica", size)
        )

        particles.append({
            "id": item,
            "kind": kind,
            "speed": speed,
            "drift": random.uniform(-0.7, 0.7),
            "t": random.uniform(0, math.tau)
        })


def animate_particles():
    for p in particles:
        item = p["id"]
        kind = p["kind"]

        p["t"] += 0.06

        dx = p["drift"] + math.sin(p["t"]) * 0.5
        dy = p["speed"]

        canvas.move(item, dx, dy)

        x, y = canvas.coords(item)

        if y > H + 25:
            canvas.coords(
                item,
                random.randint(0, W),
                -25
            )

        if x < -25:
            canvas.coords(item, W+20, y)

        elif x > W+25:
            canvas.coords(item, -20, y)

    root.after(30, animate_particles)


# ---------------- FLOATING HEARTS ----------------

floating_hearts = []

def create_floating_hearts():
    for _ in range(12):
        x = random.randint(20, W-20)
        y = random.randint(0, H)

        item = canvas.create_text(
            x, y,
            text=random.choice(["♡", "♥", "💗"]),
            fill=random.choice([
                "#FF6FAE",
                "#FF9BCB",
                "#DDA0DD"
            ]),
            font=("Helvetica", random.randint(12, 22))
        )

        floating_hearts.append({
            "id": item,
            "speed": random.uniform(0.5, 1.5)
        })


def animate_floating_hearts():
    for p in floating_hearts:
        canvas.move(p["id"], 0, -p["speed"])

        x, y = canvas.coords(p["id"])

        if y < -20:
            canvas.coords(
                p["id"],
                random.randint(20, W-20),
                H+15
            )

    root.after(45, animate_floating_hearts)


# ---------------- GLOW EFFECT ----------------

GLOW_A = (255, 182, 217)
GLOW_B = (190, 140, 255)

def glow_effect(t=0):
    k = (math.sin(t) + 1) / 2

    r, g, b = (
        int(a + (c-a)*k)
        for a, c in zip(GLOW_A, GLOW_B)
    )

    label.config(
        fg=f"#{r:02x}{g:02x}{b:02x}"
    )

    root.after(40, glow_effect, t+0.08)


# ---------------- TYPEWRITER EFFECT ----------------

def typewriter(loop=True):
    state = {
        "line": 0,
        "char": 0,
        "phase": "typing"
    }

    def step():
        li = state["line"]

        if li >= len(lyrics):
            if loop:
                state.update(
                    line=0,
                    char=0,
                    phase="typing"
                )
                root.after(1500, step)
            return

        line, char_delay, line_delay = lyrics[li]

        if state["phase"] == "typing":
            state["char"] += 1

            label.config(
                text=line[:state["char"]]
            )

            if state["char"] >= len(line):
                state["phase"] = "hold"

                root.after(
                    int(line_delay*1000),
                    step
                )
            else:
                root.after(
                    int(char_delay*1000),
                    step
                )

        else:
            label.config(text="")

            state.update(
                line=li+1,
                char=0,
                phase="typing"
            )

            root.after(300, step)

    step()


# ---------------- START ----------------

create_particles(85)
create_floating_hearts()

animate_particles()
animate_floating_hearts()
glow_effect()
typewriter()

root.mainloop()
