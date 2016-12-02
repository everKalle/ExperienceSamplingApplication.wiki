# Uuringud

## Avalike uuringute list

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/get_public_studies`

**Päringu tüüp**        
`GET`

**Sisend**
* _Puudub_

**Väljund**
* Avalike uuringute andmed json kujul. Näide:
![json_näide](http://i.imgur.com/m17DTVH.png)

***

## Ühe osaleja uuringute list

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/get_participant_studies`

**Päringu tüüp**        
`POST`

**Sisend**
* `'token'`

**Väljund**
* `'invalid_token'` - kasutaja tuvastamine ebaõnnestus
* `'nothing'` - mõni sisendväli on tühi
* Kasutaja uuringud json kujul:
![json_näide](http://i.imgur.com/E7YzzrB.png)         
`NB! võrreldes esimese päringuga, on juures väli 'join_date'`

***

## Osaleja ühineb uuringuga

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/participant_join_study`

**Päringu tüüp**        
`POST`

**Sisend**
* `'token'`
* `'study_id'`

**Väljund**
* `'success'` - uuringuga ühinemine õnnestus
* `'invalid_study'` - antud `study_id`-ga uuringut ei eksisteeri
* `'invalid_token'` - kasutaja tuvastamine ebaõnnestus
* `'nothing'` - mõni sisendväli on tühi
* `'dberror'` - andmebaasi lisamisel tekkis viga - siin üldiselt tähendab, et osaleja juba on osalejate nimekirjas

***

## Osaleja lahkub uuringust

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/participant_leave_study`

**Päringu tüüp**        
`POST`

**Sisend**
* `'token'`
* `'study_id'`

**Väljund**
* `'success'` - uuringuga ühinemine õnnestus
* `'invalid_study'` - antud `study_id`-ga uuringut ei eksisteeri
* `'invalid_token'` - kasutaja tuvastamine ebaõnnestus
* `'nothing'` - mõni sisendväli on tühi
* `'dberror'` - andmebaasist eemaldamisel tekkis viga - siin üldiselt tähendab, et osaleja tegelikult ei ole osalejate nimekirjas

***

# Tulemuste salvestamine

## Küsimustike vastuste salvestamine

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/store_study_results`

**Päringu tüüp**        
`POST`

**Sisend**
* `'token'`
* `'study_id'`
* `'answers'` - vastused CSV kujul

**Väljund**
* `'success'` - andmed on salvestatud back-endi andmebaasi
* `'invalid_study'` - antud `study_id`-ga uuringut ei eksisteeri
* `'invalid_token'` - kasutaja tuvastamine ebaõnnestus
* `'nothing'` - mõni sisendväli on tühi
* `'dberror'` - tulemuste salvestamisel andmebaasi tekkis viga

***

## Sündmuste aegade salvestamine

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/study/store_event_results`

**Päringu tüüp**        
`POST`

**Sisend**
* `'token'`
* `'event_id'`
* `'start_time'` - sündmuse algusaeg      
* `'end_time'` - sündmuse lõppaeg       

**Väljund**
* `'success'` - andmed on salvestatud back-endi andmebaasi
* `'invalid_event'` - antud `event_id`-ga sündmust ei eksisteeri
* `'invalid_token'` - kasutaja tuvastamine ebaõnnestus
* `'nothing'` - mõni sisendväli on tühi
* `'dberror'` - tulemuste salvestamisel andmebaasi tekkis viga

***

# Osalejate kontod

## Osaleja tuvastamine

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/participant/login`

**Päringu tüüp**        
`POST`

**Sisend**
* `'email'`
* `'password'` - parool hashitud kujul

**Väljund**
* `token` - kasutaja tuvastamine õnnestus
* `'invalid'` - email/parool on vale
* `'nothing'` - mõni sisendväli on tühi

***

## Osaleja konto loomine

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/participant/register`

**Päringu tüüp**        
`POST`


**Sisend**
* `'email'`
* `'password'` - parool hashitud kujul

**Väljund**
* `'success'` - konto on edukalt loodud ja salvestatud andmebaasi
* `'exists'` - antud e-maili aadressiga konto juba eksisteerib
* `'nothing'` - mõni sisendväli on tühi

***

## Osaleja konto parooli muutmine

**Aadress**      
`https://experiencesampling.herokuapp.com/index.php/participant/change_password`

**Päringu tüüp**        
`POST`


**Sisend**
* `'token'`
* `'new_password'` - uus parool hashitud kujul
* `'old_password'` - vana parool hashitud kujul

**Väljund**
* `'success'` - parool on andmebaasis edukalt muudetud
* `'invalid'` - token ja/või vana parool on valed
* `'nothing'` - mõni sisendväli on tühi