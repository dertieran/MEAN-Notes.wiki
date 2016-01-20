# Database Models

### Users
- **Collection Name:** users
- **Model:** user

```javascript
{
    email : {string}, /** UNIQUE **/
    password : {string},
}
```

### Notes
Reihenfolge: User kann Reihenfolge festlegen (Drag&Drop) oder nach Erstellungsdatum.  

title: Titel der Notiz  
content: Inhalt / Text der Notiz  
startdate: Optionale Angabe; Wann ein Termin anfängt  
enddate: Optionale Angabe; Wann ein Termin endet  
categories: Optionale Angabe; Die Notiz kann Kategorien zugeordnet werden  


    {
        title: {string}
        content: {string}
        startdate: 
        enddate: 
        categories: 
        //order or creationdate
    }


### Categories
Reihenfolge: alphabetisch

titel = Name der Kategorie  
color = Hintergrundfarbe der zugeordneten Notizen


    {
        title: {string},
        color: {int},
    }
        
