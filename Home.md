# Pronouns (local_pronouns)
ZID IT Services for Education[cite: 1]
Exported on October 06, 2026[cite: 1]
wiki.univie.ac.at[cite: 1]

## Table of Contents
* 1 Installation[cite: 2]
* 2 Notes on technical implementation[cite: 2]
* 3 Configuration / Necessary local adjustments[cite: 2]
  * 3.1 "Pseudonym" field[cite: 2]
  * 3.2 Profile fields[cite: 2]
  * 3.3 Language adjustments[cite: 2]
  * 3.4 Authentication method(s)[cite: 2]
  * 3.5 Theme/SCSS[cite: 2]
  * 3.6 Display on Moodle pages[cite: 2]
* 4 Instructions[cite: 2]

---

The local_pronouns plugin allows users to select their preferred pronouns in their Moodle profile to reflect the diversity of gender identities[cite: 3]. This can support an inclusive teaching and learning space[cite: 3].
* In the present solution, a field of the "user" table is used for storage in order to be able to use and display this information in various places in Moodle (including the participant list, grades, etc.)[cite: 3].
* Currently, only the use of the "Pseudonym" ("alternatename") field is possible, but it is repurposed for this[cite: 3].
* Currently, no configuration of another storage field is possible due to local conditions[cite: 3].

## 1 Installation
Install the plugin from Github (https://github.com/elearning-univie/moodle-local_pronouns) locally on the Moodle instance[cite: 4].
> **Note:** For the specific installation, always note the instructions in the README file of the repository, as well as the Moodle installation instructions applicable to your Moodle version[cite: 4].

## 2 Notes on technical implementation
* Users can select an entered value in their personal profile via a manual profile field ("pronouns") using a dropdown menu[cite: 5].
* Upon subsequent saving, the value is saved in the "Pseudonym" ("alternatename") field of the "user" table[cite: 5].
* If the display of user names is supplemented by "alternatename" accordingly, this value can also be displayed, for example, in the course in the participant table, the course grades, or the profile[cite: 5].
* If a value is subsequently changed, the value in "alternatename" is also updated upon saving[cite: 5]. 
* If it is removed (by selecting "-"), it is completely removed from the "alternatename" field upon saving[cite: 5].

## 3 Configuration / Necessary local adjustments
The following steps must be carried out as a result of the initial installation[cite: 6].

### 3.1 "Pseudonym" field
The pronoun value is saved in the "Pseudonym" ("alternatename") field[cite: 6]. If the field is currently enabled for users, the data stored there must be transferred to a manual profile field of the same name if necessary[cite: 6]. In any case, the original field must finally be emptied[cite: 6].

> **Attention:** The mentioned procedure assumes that the database queries and changes are carried out by expert staff in order to prevent an unintentional manipulation or deletion of data![cite: 6]

**Possible procedure:**
1. Search for all users with an entry in the "alternatename" field via database query and export as csv[cite: 6].
2. Empty the field via database query[cite: 6].
3. Create a manual profile field (.../user/profile/index.php)[cite: 6].
4. Prepare the saved data as described under "Upload users" (.../admin/tool/uploaduser/index.php) and then upload it there[cite: 6].

### 3.2 Profile fields
By default, both a "Pronouns" category and a "Pronomen (Pronouns)" profile field are created during installation under profile fields (.../user/profile/index.php)[cite: 6]. If necessary, both the position and the names of the category and profile field can be adjusted[cite: 6].

The field names are also compatible with the Multi-Language-Filter (v2) (e.g. `{mlang de}Pronomen{mlang}{mlang en}Pronouns{mlang}` → would display "Pronomen" in DE and "Pronouns" in EN)[cite: 6].

By default, the following values are defined:
* - (corresponds to "empty/reset")[cite: 6]
* sie/ihr | she/her[cite: 6]
* er/ihm | he/him[cite: 6]
* dey/dem | they/them[cite: 6]

The list can be adjusted at any time and expanded with further pronouns if necessary[cite: 6].

> **Attention:** Although the values here can also be changed via Multi-Language-Filter (v2), they are currently not displayed correctly in all Moodle displays![cite: 6]

### 3.3 Language adjustments
In order for the fields displayed to users to be named correctly, the language strings of Moodle core and currently active authentication method(s) should be adjusted[cite: 6]. These are listed below, where for example the authentication method "mnet" is listed here, in which the "Pseudonym" field is also referenced in individual places[cite: 6]. (Similar could also be the case with other authentication methods.)[cite: 7]

| Language(s) | Component/Location | String ID | Default | New |
| :--- | :--- | :--- | :--- | :--- |
| EN | core | alternatename | Alternate name | Pronouns |
| DE | core | alternatename | Pseudonym | Pronomen |
| EN | auth_mnet / core_user | privacy:metadata:mnet_external:alternatename / privacy:metadata:alternatename | An alternative name for the user. | Pronouns of the user. |
| DE | auth_mnet / core_user | privacy:metadata:mnet_external:alternatename / privacy:metadata:alternatename | Pseudonym der Person | Pronomen der Person |

*[cite: 7]*

### 3.4 Authentication method(s)
Because the value is saved in the "alternatename" field and displayed via it as described above, but is selected via the manual profile field "pronouns", users would find fields of the same name in two places[cite: 7]. If the "alternatename" field was not previously locked, it must now be locked, otherwise there would be a possibility for users to independently enter a non-predefined value, which is then displayed as "Pronouns"[cite: 7].

To do this, it is best to search for "field_lock_alternatename" in the search field in the site administration and open the settings of the found authentication methods[cite: 7]. 

The following value must be changed in any case to prevent unwanted editing by users:
* `field_lock_alternatename` => Locked[cite: 7]

If the authentication method is, for example, Shibboleth or similar, where data is taken from external systems, please additionally make the following settings:
* `field_map_alternatename` => Empty[cite: 7]
* `field_updatelocal_alternatename` => On creation[cite: 7]

> **Important:** The available settings and designations can differ depending on the authentication plugin. Check each configuration individually, especially with several active authentication methods.

### 3.5 Theme/SCSS
Because two fields of the same name "Pronouns" would be present due to the previous changes as described above, it is recommended to hide the "alternatename" field - in which the value is saved and displayed - via SCSS.

For this, enter the following in the settings of the theme used:
```css
/* Pronouns
hide used profile field (Alt. Name) */
#fitem_id_alternatename {
display: none !important;
}