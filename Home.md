# Pronouns (local_pronouns)

The local_pronouns plugin allows users to select their preferred pronouns in their Moodle profile to reflect the diversity of gender identities. This can support an inclusive teaching and learning space.
> **Note:** In the present solution, a field of the "user" table is used for storage in order to be able to use and display this information in various places in Moodle (including the participant list, grades, etc.). Currently, only the use of the "Alternate name" ("alternatename") field is possible, but it is repurposed for this. Currently, no configuration of another storage field is possible due to local conditions.

## 1 Installation
Install the plugin from Github (https://github.com/elearning-univie/moodle-local_pronouns) locally on the Moodle instance.
> **Note:** For the specific installation, always note the instructions in the README file of the repository, as well as the Moodle installation instructions applicable to your Moodle version.

## 2 Notes on technical implementation
* Users can select an entered value in their personal profile via a manual profile field ("Pronouns") using a dropdown menu.
* Upon subsequent saving, the value is saved in the "Alternate name" ("alternatename") field of the "user" table.
* If the display of user names is supplemented by "alternatename" accordingly, this value can also be displayed, for example, in the course in the participant table, the course grades, or the profile.
* If a value is subsequently changed, the value in "alternatename" is also updated upon saving. 
* If it is removed (by selecting "-"), it is completely removed from the "alternatename" field upon saving.

## 3 Configuration & further local adjustments
The following steps must be carried out as a result of the initial installation:

### 3.1 "Alternate name" field
The pronoun value is saved in the "Alternate name" ("alternatename") field. If the field is currently enabled for users, the data stored there must be transferred to a manual profile field of the same name if necessary. In any case, the original field must finally be emptied.

> **Attention:** The mentioned procedure assumes that the database queries and changes are carried out by expert staff in order to prevent an unintentional manipulation or deletion of data!

**Possible procedure:**
1. Search for all users with an entry in the "alternatename" field via database query and export as csv.
2. Empty the field via database query.
3. Create a manual profile field (.../user/profile/index.php).
4. Prepare the saved data as described under "Upload users" (.../admin/tool/uploaduser/index.php) and then upload it there.

### 3.2 Profile fields
By default, both a "Pronomen | Pronouns" category and a "Pronomen | Pronouns" profile field are created during installation under profile fields (.../user/profile/index.php). If necessary, both the position and the names of the category and profile field can be adjusted.

The field names are also compatible with the [Multi-Language-Filter (v2)](https://marketplace.moodle.com/plugins/filter_multilang2) (e.g. `{mlang de}Pronomen{mlang}{mlang en}Pronouns{mlang}` → would display "Pronomen" in DE and "Pronouns" in EN).

By default, the following values are defined:
* \- (corresponds to "empty/reset")
* sie/ihr | she/her
* er/ihm | he/him
* dey/dem | they/them

The list can be adjusted at any time and expanded with further pronouns if necessary.

> **Attention:** Although the values here can also be changed via [Multi-Language-Filter (v2)](https://marketplace.moodle.com/plugins/filter_multilang2), they are currently not displayed correctly in all Moodle sites!

### 3.3 Language customisation
In order for the fields displayed to users to be named correctly, the language strings of Moodle core and currently active authentication method(s) should be adjusted. These are listed below, including some examples of the authentication method "mnet", where the "Alternate name" field is mentioned. (The same could also be true for other authentication methods.)

| Language | Component/Location | String ID | Default | New |
| :--- | :--- | :--- | :--- | :--- |
| EN | core | alternatename | Alternate name | Pronouns |
| DE | core | alternatename | Pseudonym | Pronomen |
| EN | auth_mnet / core_user | privacy:metadata:mnet_external:alternatename / privacy:metadata:alternatename | An alternative name for the user. | Pronouns of the user. |
| DE | auth_mnet / core_user | privacy:metadata:mnet_external:alternatename / privacy:metadata:alternatename | Pseudonym der Person | Pronomen der Person |

### 3.4 Authentication method(s)
Due to the fact that the value is selected via the manual profile field "pronouns" but is saved and displayed using the "alternatename" field, the users would find fields of the same name in two places. If the "alternatename" field was not previously locked, it must now be locked, otherwise it would be possible for users to independently enter a non-predefined value, which would be displayed as a pronoun.

To do this, it is best to search for "field_lock_alternatename" in the search field in the site administration and open the settings of the found authentication methods.

The following value must be changed in any case to prevent unwanted editing by users:
* `field_lock_alternatename` => Locked

If the authentication method is, for example, Shibboleth or similar, where data is taken from external systems, please additionally make the following settings:
* `field_map_alternatename` => Empty
* `field_updatelocal_alternatename` => On creation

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
```

**Important:** This rule is for display purposes only. Locking the field via the authentication method is required independently of this (see previous point).

### Display on Moodle pages
To ensure the chosen pronoun appears in various Moodle views—such as the user profile, the course participants table, or the course grades—it must be defined in the final step.

To do this, open the User policies in the Site administration (.../admin/settings.php?section=userpolicies) and add the "alternatename" field to the end of your chosen display name format:

* `fullnamedisplay` => e.g., lastname firstname alternatename
* `alternativefullnameformat` => e.g., lastname firstname alternatename

## 4 Instructions
The University of Vienna offers the following instructions to users of Moodle: https://wiki.univie.ac.at/x/PQz6Iw