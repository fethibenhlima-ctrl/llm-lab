<img width="1181" height="95" alt="image" src="https://github.com/user-attachments/assets/892401db-7850-41fb-99f3-7d79d5c5f3bd" />
<img width="1292" height="153" alt="image" src="https://github.com/user-attachments/assets/225372bd-f9c6-4c0d-a0ec-ab6fb3db5cc0" />
<img width="1897" height="910" alt="image" src="https://github.com/user-attachments/assets/fb5fd6e7-0239-4738-a275-058ec2e862b8" />
<img width="1838" height="853" alt="image" src="https://github.com/user-attachments/assets/4da71bb8-0045-4021-b81a-a1567833251a" />
<img width="1457" height="629" alt="image" src="https://github.com/user-attachments/assets/f32438e1-8d61-48f0-b0fc-73d5c7cd55aa" />
<img width="1807" height="517" alt="image" src="https://github.com/user-attachments/assets/9f2b2abc-7b7b-49b2-99d7-7c320c7097dd" />
<img width="1829" height="853" alt="image" src="https://github.com/user-attachments/assets/854f2d69-dac5-46b3-bdf0-5070ad1fe283" />
<img width="1216" height="99" alt="image" src="https://github.com/user-attachments/assets/16faa739-e20c-4f12-9236-37525b1bfcbe" />
<img width="1905" height="778" alt="image" src="https://github.com/user-attachments/assets/41cbdd11-b100-481c-9b33-b68d1dce86d8" />
<img width="1000" height="242" alt="image" src="https://github.com/user-attachments/assets/fc2b9113-438c-4c88-adac-b3993cc95876" />
<img width="1325" height="390" alt="image" src="https://github.com/user-attachments/assets/cb486f74-ad32-4647-889a-2daedb8dbf10" />
<img width="1907" height="326" alt="image" src="https://github.com/user-attachments/assets/ef853aa6-8757-46b1-bedb-c71550fa9b90" />
<img width="929" height="251" alt="image" src="https://github.com/user-attachments/assets/1eb0ae27-ffa5-430e-a706-bfdb3e988bec" />
<img width="1000" height="98" alt="image" src="https://github.com/user-attachments/assets/40571b48-4e64-4db6-b969-262f5e21c94d" />
1. Pourquoi aucun téléchargement si le modèle est déjà dans Ollama ?

Le script cherche eps-assistant:v1 dans la sortie de ollama list. S'il l'y trouve, il saute le téléchargement, la vérification et la création, et passe directement à la mise à jour du .env. Relancer le pipeline ne recopie donc pas inutilement 2 Go.

Pour un retour en arrière, il suffit de remettre l'ancienne version dans deploy/modele.env (par exemple avec un git revert, qui restaure aussi le SYSTEM_PROMPT s'il avait changé) et de relancer le pipeline. Si l'ancien modèle est toujours dans Ollama, la bascule est quasi immédiate et ne dépend pas de S3. S'il a été supprimé, il est de nouveau téléchargé, à condition d'être encore dans le registre.

2. Que se passe-t-il si MODEL_SHA256 ne correspond pas ?

sha256sum -c échoue. Le script supprime alors le fichier, affiche « Empreinte différente… » et s'arrête avec exit 1.

Le .env n'est pas modifié, car les sed et le printf viennent après. Le modèle n'est pas non plus créé dans Ollama. Le job échoue, et l'application continue avec l'ancien modèle (à condition que le pipeline ne la redémarre pas avec une autre configuration).

Limite : l'empreinte n'est vérifiée que lors d'un téléchargement. Si eps-assistant:v1 existe déjà, un MODEL_SHA256 faux ou modifié passe inaperçu et le .env est mis à jour.

3. Pourquoi eps-assistant:v1 plutôt que eps-assistant ?

Sans étiquette, Ollama utilise :latest. Avec une étiquette de version :

Plusieurs versions coexistent : créer v2 n'écrase pas v1, ce qui permet le retour en arrière rapide.
On sait ce qui tourne : MODEL=eps-assistant:v1 dans le .env désigne une version précise.
Le test de présence a un sens : avec un nom unique pour toutes les versions, le script ne pourrait pas distinguer l'ancien modèle du nouveau.

<img width="630" height="77" alt="image" src="https://github.com/user-attachments/assets/d1e37d78-459b-4764-a68e-fd0f27839371" />
<img width="1881" height="286" alt="image" src="https://github.com/user-attachments/assets/f97d4707-faaa-462e-88bb-e889096934cf" />
