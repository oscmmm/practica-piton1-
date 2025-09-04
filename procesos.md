
def menu(saldo) :
        entrar = True

        while entrar:
         print("Bienvenido al Cajero  ATM")
         print("Consultar saldo ::1 ")
         print("Retirar Dinero ::2 ")
         print("Depositar dinero ::3 ")
         print("Salir ::4 ")


        op = open
        if op == 1 :
        #consultar
         consultar(saldo)
          #elif op == 2 :
        #depositar
        elif op == 2 :
             #depositar
            saldo_nuevov = depositar(saldo)
          #elif op == 3 :
            retirar = int(input("Cantidad a retirar: $"))
                   
        elif op == 4 :
          #  entrar = False
          entrar = False
        else :
            print("Numero invalido!")



def consultar(saldo):
    print("Su saldo actual es:", saldo)

def retirar(saldo, cantidad):
    if cantidad > saldo:
        print("Fondos insuficientes.")
    else:
        saldo -= cantidad
    return saldo


def depositar(saldo) :
    deposito = int(input("Cantidad a depositar: $"))
    saldo += deposito
    return saldo



