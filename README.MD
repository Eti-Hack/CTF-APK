# FireInTheHole
Ici nous avons remarquer en anlasant le code avec jadx que le chiffrement est base sur un vecteur d’initialisation IV et une cle recuperer depuis firebase

￼

Notre objectif est de pouvoir recupere l’IV afin de dechiffrer les cing fichier txt

￼

En effectuant une recherche Aiza (chaine de debut des cle API google ) , nous avons decouvert ces variables en claire

￼

￼

Donc nous avons recupere l’IV et la cle
￼

curl "https://fire-in-the-hole-92c34-default-rtdb.firebaseio.com/IV.json"

"WFLjr63DwQ4GrDNAMLvBsw=="           
                                                                                                          
┌──(kali㉿kali)-[~/Desktop/SEC MOBILE]
└─$ curl "https://fire-in-the-hole-92c34-default-rtdb.firebaseio.com/Key.json"

"BwKZIxIyEkMyRK+uvyrDxA=="                                                                                                                     



Ensuite nous avons dechciffrer les 5 fichiers textes avec l’IV et la cle 
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
import base64

key = base64.b64decode("BwKZIxIyEkMyRK+uvyrDxA==")
iv  = base64.b64decode("WFLjr63DwQ4GrDNAMLvBsw==")

files = ["one.txt", "Two.txt", "Three.txt", "Four.txt", "Five.txt"]

for fname in files:
    try:
        with open(fname, "rb") as f:
            ciphertext = f.read()
        cipher = AES.new(key, AES.MODE_CBC, iv)
        decrypted = unpad(cipher.decrypt(ciphertext), AES.block_size)

        # Détecte le type de fichier
        if decrypted[:4] == b'\x89PNG':
            ext = ".png"
        elif decrypted[:2] == b'\xff\xd8':
            ext = ".jpg"
        elif decrypted[:4] == b'%PDF':
            ext = ".pdf"
        else:
            ext = ".bin"

        # Sauvegarde le fichier déchiffré
        outname = fname.replace(".txt", ext)
        with open(outname, "wb") as f:
            f.write(decrypted)
        print(f"{fname} → sauvegardé comme {outname}")

    except Exception as e:
        print(f"{fname} → erreur : {e}")

￼
---



# ezmobile
En analysant le package apk avec jadx nous avons remarque que pendant la comparaison de l’entrer utilsateur avec le Flag , ce dernier est recupere depuis

￼

Ainsi nous avons acceder au fichier string.xml et l’avons trouve

￼
￼





