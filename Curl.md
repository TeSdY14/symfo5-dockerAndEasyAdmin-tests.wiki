Obtenir l'entête d'une page : 
```
curl -X HEAD -I https://127.0.0.1:8000 --ssl-no-revoke 
```
OU
```
curl -X GET -I https://127.0.0.1:8000 --ssl-no-revoke
```
Option : "**_--ssl-no-revoke_**" est ajouté afin de solutionner le problème de certificat 

Si cette option n'est pas ajouté 

soit : 

- Aucune réponse 
```
C:\Projets Symfony\guestbook>curl -s -X -I HEAD https://127.0.0.1:8000

C:\Projets Symfony\guestbook>
```

- ou un message d'avertissement 
```
C:\Projets Symfony\guestbook>curl https://127.0.0.1:8000/
curl: (35) schannel: next InitializeSecurityContext failed: Unknown error (0x80092012) - La fonction de révocation n’a pas pu
vérifier la révocation du certificat.

C:\Projets Symfony\guestbook>
```

