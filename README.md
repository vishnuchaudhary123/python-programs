# Draw a heart shape using nested loops.


def draw_heart(width=30, height=15):
    for y in range(height, -1, -1):
        line = ""
        for x in range(-width, width + 1):
            heart_formula = ((x * x + y * y - 1) ** 3) - (x * x * y * y * y)
            if heart_formula <= 0:
                line += "*"
            else:
                line += " "
        print(line.center(width * 2))


if __name__ == "__main__":
    draw_heart()
