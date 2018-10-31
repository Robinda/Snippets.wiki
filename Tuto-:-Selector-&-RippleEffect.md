# Effets sur les items d'une liste au clic (RippleEffect ou Selector)

## Avec le Ripple Effect : 

**Note** : Le RippleEffect n'est disponible que pour les device avec l'API 21+ (Android 5.0 Lollipop).

Pour ceux possédant une API <21, le clic sur un item d'un RecyclerView modifie seulement sa couleur de fond (pas de ripple effect). 
Il convient donc d'utiliser obligatoirement des `Selectors` (voir plus bas), ou bien de faire appel à des [librairies customs](https://stackoverflow.com/a/26604471/3681880).

En résumé : 
Dans mon appli, si la `targetSdkVersion` est `28` (Android 9) et la `minSdkVersion` est : 
- `21+` : je peux utiliser un `background` avec un RippleEffect sur n'importe quel row (tous les devices seront compatibles), ou bien avec un `Selector` classique si préféré.
- `<21` : je peux utiliser uniquement un `background` avec un RippleEffect pour les devices à partir de 21+ et obligatoirement avec un `Selector` pour ceux <21. Je vais donc devoir créer 1 fichier _custom_ripple.xml_ avec un `Selector` pour les versions <21 (à mettre dans le dossier `drawable`) et 1 fichier du même nom _custom_ripple.xml_ avec `RippleEffect` que je devrai mettre dans un sous-dossier `drawable/V21`.

### Ripple Effect basique (par défaut) 

La solution la plus simple est simplement d'ajouter une de ces 2 lignes dans le background de l'élément racine du `row.xml` : 
- `android:background="?android:attr/selectableItemBackground"`
- `android:background="?attr/selectableItemBackground"`

Ainsi que les attributs `clickable` and `focusable` : 

      android:clickable="true"  
      android:focusable="true"  

Élément racine final de `row.xml` : 

    <?xml version="1.0" encoding="utf-8"?>  
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"  
      android:layout_width="match_parent"  
      android:layout_height="wrap_content"  
      android:padding="6dip"  
      android:clickable="true"  
      android:focusable="true"  
      android:background="?android:attr/selectableItemBackground">

Pour modifier la couleur par défaut, du RippleEffect (ici gris), il faut ajouter `colorControlHighlight` dans le fichier `values/styles.xml` : 

```
<resources>
    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
        <item name="colorControlHighlight">@color/colorPrimaryDark</item>
    </style>
</resources>
```

### Ripple Effect personnalisé

![](https://i.stack.imgur.com/s7u4Y.gif)

#### Pour les devices avec API <21 : Pas disponible, voir section `Selectors`
#### Pour les devices avec API 21+ : 

**Note :** Si la `minSdkVersion` de l'appli est <21, il faut veiller à créer au préalable un sous-dossier V21 dans le dossier `drawable` pour que les devices compatibles (avec API 21+) utilisent ce fichier, et ceux incompatibles (avec API <21)  utilisent celui dans le `drawable` général avec un Selector (voir suite).
Si la `minSdkVersion` est 21+, il est inutile de créer un sous-dossier (tous les devices sont compatibles).

Clic droit sur le dossier `res/drawable` et choisir **New > Drawable resource file**. 
Renommer en _custom_ripple.xml_, cliquer sur OK et coller le code suivant : 

_custom_ripple.xml_

```
<?xml version="1.0" encoding="utf-8"?>
<ripple xmlns:android="http://schemas.android.com/apk/res/android"
    android:color="@color/colorAccent">

    <item
        android:id="@android:id/mask"
        android:drawable="@android:color/white" />
</ripple>
```

Si on définit un `mask`, le Ripple Effect va être dessiné sur la surface de ce masque opaque, sinon directement sur le layout du row (voir [exemple](http://michaelevans.org/blog/2015/05/07/android-ripples-with-rounded-corners)).

Si nécessaire, pour que les devices avec une API <21 bénéficient également d'un effet au clic, on va crée un `Selector` du même nom mais celui-ci sera à placer dans le dossier `drawable` général (pas `/V21`) : 

_custom_ripple.xml_

```
<?xml version="1.0" encoding="utf-8"?>  
<selector xmlns:android="http://schemas.android.com/apk/res/android">  
    <item android:state_pressed="true" android:drawable="@color/colorAccent" />  
    <item android:state_pressed="false" android:state_selected="true" android:drawable="@color/blue" />  
    <item android:drawable="@color/white" />  
</selector>
```

- `<item android:state_pressed="true" android:drawable="@color/colorAccent" />` : couleur de la ligne lorsqu'on clic dessus

- `<item android:state_pressed="false" android:state_selected="true" android:drawable="@color/blue" />` : couleur de la ligne lorsqu'elle est sélectionnée

- `<item android:drawable="@color/white" />` : couleur de la ligne dans son état normal


### Définir en tant que background

Dans l'élément racine du layout du `row`, on va définir le `background` avec le _custom_ripple.xml_ créé : 

`android:background="@drawable/custom_ripple"`

Avec notre exemple précédent, cela donne : 

```
<?xml version="1.0" encoding="utf-8"?>  
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"  
  android:layout_width="match_parent"  
  android:layout_height="wrap_content"  
  android:padding="6dip"  
  android:clickable="true"  
  android:focusable="true"  
  android:background="@drawable/custom_ripple">
```


***


## Avec un Selector classique :

Utilisé pour mettre en surbrillance (`selected` & `pressed`) une ligne de la liste à l'aide de `Selector`.

Convient à toutes les versions d'Android, peut être utilisé sur des API <21 et 21+.


### Création du `Selector` : 

Clic droit sur le dossier `res/drawable` et choisir **New > Drawable resource file**. Renommer en _custom_selector.xml_, cliquer sur OK et coller le code suivant :

_custom_selector.xml_

```
<?xml version="1.0" encoding="utf-8"?>  
<selector xmlns:android="http://schemas.android.com/apk/res/android">  
    <item android:state_pressed="true" android:drawable="@color/colorAccent" />  
    <item android:state_pressed="false" android:state_selected="true" android:drawable="@color/blue" />  
    <item android:drawable="@color/white" />  
</selector>
```

### Définir en tant que background

Dans l'élément racine du layout du `row`, on va définir le `background` avec le _custom_selector.xml_ créé : 

`android:background="@drawable/custom_selector"`

Avec notre exemple précédent, cela donne : 

```
<?xml version="1.0" encoding="utf-8"?>  
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"  
  android:layout_width="match_parent"  
  android:layout_height="wrap_content"  
  android:padding="6dip"  
  android:clickable="true"  
  android:focusable="true"  
  android:background="@drawable/custom_selector">
```


***
Sources : 

http://blog.nkdroidsolutions.com/android-ripple-effect-example-code/

https://stackoverflow.com/questions/30931889/adding-ripple-effect-to-recyclerview-item

https://stackoverflow.com/questions/39138315/how-to-highlight-selected-item-in-recyclerview

https://developer.android.com/reference/android/graphics/drawable/RippleDrawable


