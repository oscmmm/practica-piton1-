# practica-piton1-

import procesos as p
saldo = 1000
pin = 1234
intentos = 3



while intentos <= 3 :
    pin_user = int(input("Introduce tu PIN: "))
    if pin == pin_user:
        p.menu(saldo)
    elif pin != pin_user:
           intentos -= 1
    elif intentos == 0:
          print("❌Cuenta bloqueada❌")
          exit()
    else :
        print("PIN incorrecto, te quedan", intentos, "intentos")
        continue
