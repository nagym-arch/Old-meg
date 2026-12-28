# Old-meg
Ha megoldod add meg válaszod
# VIP Cinema Ticket Decoder v1.20.1
import webbrowser

def unlock_date():
    passenger = "Te"
    location = "Németország -> Minecraft Mozi"
    distance_km = 950  # irreleváns, ha van WebDisplays

    # TODO: illeszd össze a részeket a végleges jegyhez!
    part_1 = "https://drive.google.com/"
    part_2 = "drive/folders/"
    part_3 = "1AboYw885c-XJ2twm3MrtrQ2LSmegsONH?usp=sharing"

    secret_ticket = part_1 + part_2 + part_3
    print(f"Sikeres dekódolás ({passenger}): {secret_ticket}")

if __name__ == "__main__":
    unlock_date()
