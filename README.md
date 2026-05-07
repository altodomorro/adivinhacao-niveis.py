import random

def jogar():
    print("--- Bem-vindo ao Jogo de Adivinhação ---")
    print("Escolha a dificuldade:")
    print("1 - Fácil (1 a 10, 5 tentativas)")
    print("2 - Médio (1 a 50, 7 tentativas)")
    print("3 - Difícil (1 a 100, 10 tentativas)")
    
    # Seleção de dificuldade
    dificuldade = input("Digite o nível (1, 2 ou 3): ")

    # Configuração baseada na dificuldade
    if dificuldade == '1':
        numero_secreto = random.randint(1, 10)
        max_tentativas = 5
        limite = 10
    elif dificuldade == '2':
        numero_secreto = random.randint(1, 50)
        max_tentativas = 7
        limite = 50
    elif dificuldade == '3':
        numero_secreto = random.randint(1, 100)
        max_tentativas = 10
        limite = 100
    else:
        print("Opção inválida, iniciando no modo Fácil por padrão.")
        numero_secreto = random.randint(1, 10)
        max_tentativas = 5
        limite = 10

    print(f"\nEstou pensando em um número entre 1 e {limite}. Você tem {max_tentativas} tentativas.")

    # Loop do jogo
    acertou = False
    for tentativa in range(1, max_tentativas + 1):
        palpite = int(input(f"Tentativa {tentativa}/{max_tentativas}. Digite seu palpite: "))

        if palpite == numero_secreto:
            print(f"Parabéns! Você acertou o número em {tentativa} tentativas.")
            acertou = True
            break
        elif palpite < numero_secreto:
            print("Quase lá! Tente um número maior.")
        else:
            print("Quase lá! Tente um número menor.")

    if not acertou:
        print(f"Suas tentativas acabaram. O número era {numero_secreto}.")

    print("Fim do jogo!")

# Executa o jogo
jogar()
