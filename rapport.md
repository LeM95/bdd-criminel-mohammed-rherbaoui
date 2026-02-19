Ouvrir la base de donnée avec `.open nom.db` 

tout d'abord voir la liste des table dispo avec `.tab` et puis
`.schema` sur les table pour voir se qu'elle possede comme column

__liste des tableau__:

`crime_scene_report` `get_fit_now_check_in`    
`interview`
`drivers_license`         `get_fit_now_member`     
`person`
`facebook_event_checkin`  `income`                  
`solution`


```sql
SELECT * FROM crime_scene_report;
```
puis verifier se qu'elle contient (trop d'information)

on c'est que la date est le 15/01/2018 a SQLCity donc on ajoute des conditions 
```sql
SELECT * FROM crime_scene_report WHERE city = 'SQL City' and date = 20180115;
```

donc maintenant on a deux temoins:

Quelqu'un qui habite à la dernière maison de __Northwestern Dr__
Annabel qui habite quelque part sur __Franklin Ave__
maintenant essaiyant de les localisée 
dans la base de donnée `person`
on essaiye de trouver annabel 
```sql
SELECT * from person where name like '%annabel%' and address_street_name='Franklin Ave';
```
__Info trouver :__ 
| ID | Nom | License ID | Numéro Adresse | Rue | SSN |
|:---|:---|:---:|:---:|:---|:---|
| 16371 | Annabel Miller | 490173 | 103 | Franklin Ave | 318771143 |

trouvant maintenant l'autre temoins 
```sql
SELECT * FROM person WHERE address_street_name = 'Northwestern Dr'
AND address_number = (SELECT MAX(address_number) FROM person WHERE address_street_name = 'Northwestern Dr');
```
__Info trouver :__ 
| ID | Nom | License ID | Numéro Adresse | Rue | SSN |
|:---|:---|:---:|:---:|:---|:---|
| 14887 | Morty Schapiro | 118009 | 4919 | Northwestern Dr | 111564949 |

allons voir leur interview :
```sql
select name,transcript from person inner join interview on id = person_id where name = 'Annabel Miller' or name ='Morty Schapiro'; 
```

| Témoin | Déclaration |
|:---|:---|
| Morty Schapiro | J'ai entendu un coup de feu et puis j'ai vu un homme s'enfuir. Il avait un sac "Get Fit Now Gym". Le numéro de membre sur le sac commençait par "48Z". Seuls les membres gold ont ces sacs. L'homme est monté dans une voiture avec une plaque qui incluait "H42W". |
| Annabel Miller | J'ai vu le meurtre se produire, et j'ai reconnu le tueur de ma salle de gym quand j'ai fait du sport le 9 janvier. |

```sql
select get_fit_now_member.id , person.name , membership_status from get_fit_now_member inner join person on person.id = person_id where membership_status = 'gold' and get_fit_now_member.id like '48Z%'; 
```
on Verifie si nous avant des personne qui sont des membres `gold` et que leur numero commencée par `48Z`
| ID Gym | Nom | Statut |
|:---|:---|:---|
| 48Z7A | Joe Germuska | gold |
| 48Z55 | Jeremy Bowers | gold |

on verifie aussi la plaque d'immatriculation 

```sql
 select get_fit_now_member.id, person.name, membership_status, plate_number
 from get_fit_now_member 
 inner join person on person.id = person_id 
 inner join drivers_license on drivers_license.id = person.license_id 
 where membership_status = 'gold' 
 and get_fit_now_member.id like '48Z%' 
 and plate_number like '%H42W%';
```
__Resulta__ :
| ID Gym | Plaque | Nom | Statut |
|:---|:---|:---|:---|
| 48Z55 | 0H42W2 | Jeremy Bowers | gold |
 meurtrier est Jeremy Bowers puis en verifie si il ya un interview 

  ```sql
  select name,transcript  from interview inner join person on person_id = id where name = 'Jeremy Bowers';
  ```
| Nom | Déclaration |
|:---|:---|
| Jeremy Bowers | J'ai été engagé par une femme avec beaucoup d'argent. Je ne connais pas son nom mais je sais qu'elle mesure environ 5'5" (165 cm) ou 5'7" (170 cm). Elle a les cheveux roux et elle conduit une Tesla Model S. Je sais qu'elle a assisté au Concert de la Symphonie SQL 3 fois en décembre 2017. |

avec c'est information on peux chercher qui la engager 

```sql
select name,event_name,date,car_make from facebook_event_checkin inner join person on facebook_event_checkin.person_id = person.id inner join drivers_license on drivers_license.id = person.license_id where date like '%201712%' and event_name like '%SQL Symphony Concert%' and car_make like '%Tesla%' group by name having count(*) >= 3;
```
| Nom | Événement | Date | Voiture |
|:---|:---|:---|:---|
| Miranda Priestly | SQL Symphony Concert | 20171206 | Tesla |

donc la personne qui a engager `Jeremy Bowers` est `Miranda Priestly`

