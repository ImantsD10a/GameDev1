
# GameDev1

import pygame
import random
import sys

# Pygame inicializācija
pygame.init()

# Ekrāna izmērs
WIDTH, HEIGHT = 600, 400
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Monētu vākšana")

# Krāsas
WHITE = (255, 255, 255)
BLUE = (50, 100, 255)
GOLD = (255, 215, 0)
BLACK = (0, 0, 0)

# Spēlētāja kvadrāts
player_size = 40
player_x, player_y = WIDTH // 2, HEIGHT // 2
player_speed = 5

# Monēta
coin_radius = 10
coin_x = random.randint(coin_radius, WIDTH - coin_radius)
coin_y = random.randint(coin_radius, HEIGHT - coin_radius)

# Score
score = 0
font = pygame.font.SysFont("Arial", 28)

# FPS
clock = pygame.time.Clock()

# Galvenais cikls
while True:
    # Notikumu apstrāde
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    # Kustība ar bultiņām
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and player_x > 0:
        player_x -= player_speed
    if keys[pygame.K_RIGHT] and player_x < WIDTH - player_size:
        player_x += player_speed
    if keys[pygame.K_UP] and player_y > 0:
        player_y -= player_speed
    if keys[pygame.K_DOWN] and player_y < HEIGHT - player_size:
        player_y += player_speed

    # Sadursme ar monētu
    player_rect = pygame.Rect(player_x, player_y, player_size, player_size)
    coin_rect = pygame.Rect(coin_x - coin_radius, coin_y - coin_radius, coin_radius*2, coin_radius*2)

    if player_rect.colliderect(coin_rect):
        score += 1
        coin_x = random.randint(coin_radius, WIDTH - coin_radius)
        coin_y = random.randint(coin_radius, HEIGHT - coin_radius)

    # Zīmēšana
    screen.fill(WHITE)
    pygame.draw.rect(screen, BLUE, player_rect)
    pygame.draw.circle(screen, GOLD, (coin_x, coin_y), coin_radius)

    # Rezultāta parādīšana
    score_text = font.render(f"Score: {score}", True, BLACK)
    screen.blit(score_text, (10, 10))

    pygame.display.flip()
    clock.tick(60)
