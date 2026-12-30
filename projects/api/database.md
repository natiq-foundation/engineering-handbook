<!--
IMPORTANT: Delete both comment blocks when you are done editing.
-->

<!--
Open questions to resolve:
- `django_sessions` — Django's stock table is `django_session` (singular).
  Confirm whether this is a rename or a typo.
- `quran_romsurahayahs` — confirm spelling ("romsurahayahs" vs "rasm_surah_ayahs").
- `quran_ayahbreaker` / `quran_wordbreaker` — both list `account_customuser`
  twice; identify the two roles (e.g. created_by / updated_by).
- `knox_authtoken` — purpose marked "pending inspection"; fill in once confirmed.
-->

# Database - API

**Status**: In Progress

## Account

### account_customuser

- **Purpose**: Stores user accounts and profile information.
- **Relations**: `account_customuser_groups`, `account_customuser_user_permissions`, `account_username`

### account_customuser_groups

- **Purpose**: Intermediate table for user–group relationships.
- **Relations**: `account_customuser`, `auth_group`
- **Notes**: Join table (M2M).

### account_customuser_user_permissions

- **Purpose**: Intermediate table for user–permission relationships.
- **Relations**: `account_customuser`, `auth_permission`
- **Notes**: Join table (M2M).

### account_username

- **Purpose**: Stores the different names associated with a user.
- **Relations**: `account_customuser`

### auth_permission

- **Purpose**: Stores user and group permissions.
- **Relations**: `auth_group_permissions`

### auth_group

- **Purpose**: Stores user groups.
- **Relations**: `auth_group_permissions`, `account_customuser_groups`

### auth_group_permissions

- **Purpose**: Intermediate table for group–permission relationships.
- **Relations**: `auth_group`, `auth_permission`
- **Notes**: Join table (M2M).

## Django System

### django_admin_log

- **Purpose**: Stores actions performed through Django Admin.
- **Relations**: `account_customuser`, `django_content_type`

### django_content_type

- **Purpose**: Stores metadata about installed Django models.
- **Relations**: `none`

### django_migrations

- **Purpose**: Tracks applied database migrations.
- **Relations**: `none`

### django_sessions

- **Purpose**: Stores user session data and expiration information.
- **Relations**: `none`
- **Notes**: See open questions — confirm table name (`django_session` is Django's default).

### knox_authtoken

- **Purpose**: Stores authentication tokens (django-rest-knox).
- **Relations**: `account_customuser`
- **Notes**: Purpose marked "pending model and relationship inspection" — confirm.

## Core

### core_request

- **Purpose**: Stores information about requests and responses.
- **Relations**: `none`

### core_publicdocument

- **Purpose**: Stores publicly accessible documents.
- **Relations**: `none`

### core_file

- **Purpose**: Stores uploaded file metadata and storage information.
- **Relations**: `account_customuser`

### core_notification

- **Purpose**: Stores notifications and their status for users.
- **Relations**: `account_customuser`

## Quran

### quran_rasmolmushaf

- **Purpose**: Stores Rasm al-Mushaf information.
- **Relations**: `quran_romsurahayahs`, `quran_takhtit`

### quran_romsurahayahs

- **Purpose**: Associates a Rasm al-Mushaf with a Surah and Ayah.
- **Relations**: `quran_rasmolmushaf`
- **Notes**: Confirm spelling of table name.

### quran_provenance

- **Purpose**: Stores provenance records, with optional one-to-one parent–child relationships.
- **Relations**: `quran_transmission`
- **Notes**: Self-referencing (parent/child) optional one-to-one.

### quran_transmission

- **Purpose**: Stores Quran transmission information.
- **Relations**: `quran_provenance`, `quran_wordtext`, `quran_translation`, `quran_recitation`

### quran_surah

- **Purpose**: Stores Quran surah information.
- **Relations**: `account_customuser`, `quran_surahname`, `quran_romsurahayahs`, `quran_recitationsurah`

### quran_ayah

- **Purpose**: Stores Quran ayah information.
- **Relations**: `quran_surah`, `quran_ayahbreaker`

### quran_word

- **Purpose**: Stores Quran word information.
- **Relations**: `quran_ayah`, `quran_wordtext`, `quran_wordbreaker`, `quran_recitationsurahtimestamp`

### quran_wordtext

- **Purpose**: Stores text associated with Quran words.
- **Relations**: `quran_word`, `quran_transmission`

### quran_translation

- **Purpose**: Stores Quran translation information.
- **Relations**: `quran_transmission`, `quran_ayahtranslation`

### quran_ayahtranslation

- **Purpose**: Stores translation text for individual ayahs.
- **Relations**: `quran_ayah`, `account_customuser`

### quran_takhtit

- **Purpose**: Stores Takhtit information.
- **Relations**: `quran_rasmolmushaf`

### quran_ayahbreaker

- **Purpose**: Stores ayah boundary/breaking information.
- **Relations**: `quran_ayah`, `quran_takhtit`, `account_customuser` (×2)
- **Notes**: Source lists `account_customuser` twice — identify both roles.

### quran_wordbreaker

- **Purpose**: Stores word boundary/breaking information.
- **Relations**: `quran_word`, `quran_takhtit`, `account_customuser` (×2)
- **Notes**: Source lists `account_customuser` twice — identify both roles.

### quran_recitation

- **Purpose**: Stores Quran recitation information.
- **Relations**: `quran_transmission`, `account_customuser` (×2), `quran_recitationsurah`

### quran_recitationsurah

- **Purpose**: Associates a recitation with a surah and its audio file.
- **Relations**: `quran_recitation`, `quran_surah`, `core_file`

### quran_recitationsurahtimestamp

- **Purpose**: Stores timestamps for recited surahs.
- **Relations**: `quran_recitationsurah`, `quran_word`

### quran_surahname

- **Purpose**: Stores the different names of a surah.
- **Relations**: `quran_surah`