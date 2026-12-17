
def show_menu():
    print("\n---daftarche telefhon ---")
    print("1.ezafeh kardan mokhatab   ")
    print("2.jastajvi mokhatab  ")
    print("3.hazf mokhatab   ")
    print("4.namayesh mokhatabin   ")
    print("5.khroj ")

def add_contact():
    name = input("nam mokhatab : ")
    phone = input("shmareh talfan : ")
    contacts[name] = phone
    print(f"{name}ba shmareh{phone}ezafeh shod.")

def search_contact():
    name = input("nam mokhatab baraye jastajo: ")
    if name in contacts:
        print(f"{name}: {contacts[name]}")
    else:
        print("mokhatab pida neshod.")

def delete_contact():
    name = input("nam mokhatab baraye hazf: ")
    if name in contacts:
        del contacts[name]
        
        print(f"{name}hazf shod.")
    else:
        print("mokhatab pida neshod.")

def show_all_contacts():
    if contacts:
        print("\n---hmeh mokhatabin---")
        for name, phone in contacts.items():
            print(f"{name}: {phone}")
    else:
        print("hich mokhatabi sabat neshodeh est.")


contacts={}
while True:
    show_menu()
    choice = input("entekhab shma: ")
    
    if choice == "1":
        add_contact()
    elif choice == "2":
        search_contact()
    elif choice == "3":
        delete_contact()
    elif choice == "4":
        show_all_contacts()
    elif choice == "5":
        print("khodahafez. khroj az barnameh")
        break
    else:
        print("entekhab namotabrast dobareh talash konid.")
