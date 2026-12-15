---
title: "Personal Data Portability Archive"
abbrev: "PDPArchive"
category: std

docname: draft-ietf-mailmaint-pdparchive-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Applications and Real-Time"
workgroup: mailmaint
keyword:
 - email
 - calendaring
 - archive
 - personal
 - portability
venue:
  group: mailmaint
  type: "Working Group"
  mail: "mailmaint@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/mailmaint/"
  github: "lisad/draft-happel-mailmaint-pdparchive"
  latest: "https://lisad.github.io/draft-happel-mailmaint-pdparchive/draft-ietf-mailmaint-pdparchive.html"

author:
 -
    ins: H.J. Happel
    fullname: Hans-Joerg Happel
    organization: audriga
    email: hans-joerg@audriga.com
 -
    ins: L. Dusseault
    fullname: Lisa Dusseault
    organization: Data Transfer Initiative
    email: lisa@dtinit.org

 -
    ins: A. Melnikov
    fullname: Alexey Melnikov
    organization: "Isode Ltd"
    email: Alexey.Melnikov@isode.com

normative:

  RFC5322:

  CardDAV: RFC6352

  RFC8474:

  JMAP: RFC8621

  JSCalendar: RFC8984

  JSContact: RFC9553

  RFC9610:

  RFC9051:

  JMAPCalendars: I-D.ietf-jmap-calendars

  IJSON: RFC7493

  POSIX:
    title: "IEEE Standard for Information Technology--Portable Operating System Interface (POSIX) Base Specifications, Issue 8"
    seriesinfo:
      IEEE Std: 1003.1-2024
    target: https://pubs.opengroup.org/onlinepubs/9799919799/
    author:
     - org: IEEE and The Open Group
    date: 2024

  RFC1952:

  RFC8878:

informative:

  RFC822:

  IMAP4: RFC3501

  RFC2822:

  MBOX: RFC4155

  RFC4314:

  CalDAV: RFC4791

  iCalendar: RFC5545

  RFC5598:

  RFC6154:

  vCard: RFC6350

  RFC7162:

  RFC7942:

  RFC8610:

  PST:
    title: "[MS-PST]: Outlook Personal Folders (.pst) File Format"
    target: https://learn.microsoft.com/en-us/openspecs/office_file_formats/ms-pst/141923d5-15ab-4ef1-a524-6dce75aae546
    author:
     - org: Microsoft
    date: false

  GoogleTakeout:
    title: Google Takeout
    target: https://takeout.google.com/settings/takeout
    author:
     - org: Google
    date: false

  ZIPAES:
    title: "AES Encryption Information"
    target: https://www.winzip.com/en/support/aes-encryption/
    author:
     - org: WinZip Computing
    date: false


...

--- abstract

This document proposes the Personal Data Portability Archive format (PDPA), suitable for import/export, backup/restore, and data transfer scenarios for personal data.


--- middle

# Introduction

As part of communication protocols, the IETF has standardized a number of data formats such as the Internet Message Format {{RFC5322}},  {{vCard}},  {{iCalendar}}, or, more recently, {{JSContact}} and {{JSCalendar}}.

While mainly designed for interoperability, many of these data formats have also become popular for data portability, i.e., the import/export of data across different services. The growing importance of data portability however demands an open standard archive format which can deal with different types of personal data in a homogeneous fashion.

To this end, this document proposes the Personal Data Portability Archive format (PDPArchive), suitable for import/export, backup/restore, and data transfer scenarios for personal data. It is compatible with both IMAP and JMAP and should be suitable as an interchange format between related software and services such as for email, contacts, calendaring, tasks, or files.

The approach is to define JSON formats, folder structure, and a common compression format.  Additional specifications will likely define a protocol how these files can be requested from, imported into, or transferred between servers, but this specification can be used as-is with user-directed imports or exports.

# Conventions and Definitions

The term "personal data" refers to persistent data which users created and managed within applications or services. Classic examples are emails, contacts, calendars, tasks, notes, or files. Other examples might be fitness tracking records, energy bills, or location history.

The term "data portability" refers to the right or technical procedure to use or transfer personal data across different applications or services.

The terms "message" and "email message" refer to "electronic mail messages" or "emails" as specified in {{RFC5322}}. The term "Message User Agent" (MUA) denotes an email client application as per {{RFC5598}}.

{::boilerplate bcp14-tagged}

# Goals

The core goal is to provide an open and extensible archive and transfer format for personal data. This includes data types that are subject of existing IETF protocols, such as email and groupware data (e.g., contacts, calendars, tasks) but may also include further types of personal data.

Goals will be refined by use cases and cross-cutting technical goals in the following sub-sections.

JSON is used as a widely interoperable base format that systems can easily translate their internal data representation into. Wherever possible, fields, values and data structures are derived from existing IMAP/JMAP specifications to remain compatible with both.

## Use cases

Many of these use cases benefit greatly from a simple, read-only export format,
compared to having IMAP and CalDAV access to personal data.   While these use cases may suggest interesting niche features, adding those may be left to future specs. For example, legal and forensics use cases might benefit from signing features, but nevertheless this specification would advance those use cases even without signing features.


### Data portability

A main use case for the novel format is to allow exporting the full user data managed by services or software products into a simple file (or set of files) which is under full control of the user.

The user might use such an export for backup, archiving, or for importing when switching to another service or software (i.e., migration).

Depending on the type of data, exporting/importing can be a time-consuming process. Particularly for the case of switching services, PDPA should allow to minimize the time period during which a user cannot use the origin system but also the destination system is not yet ready.

### Read-only data access

General access to data powers all kinds of analysis and applications.  Exporting content and metadata in a structure suitable for ease of use in data pipelines or analysis tools would make these much easier.


### Incremental data access

Beyond snapshot backups/exports, the format should optionally allow for incremental data
access - knowing what new data has been added.

* Automated maintenance of a permanent, incremental mirror of user data, e.g. for instant restore
* Compliance or audit logs
* Spam tracking and analysis
* CRM or productivity integration scenarios that are read-only


### Synchronization

Data portability does not just allow users to switch from one service to another one, but to let users benefit from 3rd party services with ongoing access to their data (authorized by the user).  Simple synchronization features could make this much better.

For example, current online systems that allow importing contacts are not often suited to maintaining one's address book on two systems. Re-importing a contact into a system that already has that contact often results in duplicating the exact same contact, whether or not there have been edits, making repeated synchronization practically infeasible. It should be easy to do a significantly better job of this with some attention to object IDs and modification timestamps.

We however do not attempt to solve two-way synchronization via export files.  It would require significant additional work to allow two systems, neither of which is agreed-upon to be the source of truth, to reliably synchronize changes from both. In comparison, solving one-way synchronization only requires agreed-upon usage of existing fields and values.

### Dataset exchange

PDPArchive should be usable to exchange and share larger data sets than just one user, or to share a single user's data outside the context where the user knows what it is and where it came from.

Potential applications of this are:

* The ability to exchange test data and known mailstore state, e.g. for conformance testing or internal functional tests
* Legal discovery and forensics use cases may benefit from a standard export format, such that investigators can expect a great deal of consistency when collecting data from different systems.
* Researchers may be able to collect archive files through data donations and use as input to research.


### Data persistence

The format MAY be used as a development-time active persistence layer for user data in, e.g., email clients or applications. It is not intended as, or suitable for, a production-level persistence layer.

## Technical Goals

Besides actual use cases, there are a number of side requirements and goals for PDPA.

### Email standards compatibility

Data definitions have to be compatible with widespread calendar and email standards, although need not be limited to only what is in those standards.  Data serialization formats should aim for compatibility with JMAP data formats for the sake of interoperability and synergies in software libraries.

Dedicated JMAP API methods or client/server protocol messages for exporting and importing the format described here are out of scope of this document.  Server-to-server transfer protocols for sending or requesting this format are out of the scope of this document.

Due to its specifics and ubiquitous usage, the Internet Message Format {{RFC5322}}; latest revision of {{RFC2822}}/{{RFC822}} should be the core of representing individual email data.

This specification should ideally describe mappings between PDPA and existing mailbox persistence schemes such as Maildir or {{MBOX}}.

### Interoperability

It should be mostly possible to use personal data exports from one system with different software or services.  When a source exports personal data it can include all the information it would need for a fully-functional import, _however_ destination systems running different software may not be able to import all of that information (especially if it includes non-standard features) and use it exactly the same way.  This specification does not attempt to achieve perfect interoperability between diverse systems, but instead to make reasonable trade-offs.

### Extensibility

This format should be extensible to accommodate types of personal data not explicitly mentioned or foreseen when writing these specs.

### Flexible granularity

This format should allow flexible granularity in two ways:

1) It should enable easy access to separate types of data (e.g., emails vs. contacts), e.g. to allow for partial imports or exports

2) While ideally representable as a single file, archives may also span several files due to reasons such as file size restrictions or incremental generation logic.

(The ability for a user to export and/or backup an entire email account requires some accommodation of large amounts of data and risks of interruptions in downloads.  Splitting exports into multiple files during export is one possible solution.)

### Accessible for local tooling

PDPA should allow easy access for local tools (e.g., CLIs). While this may sound obvious, it is a key factor for the intended versatility of the format.

### Efficiency

Since certain kinds of personal data might involve large quantities of data, major use cases for PDPA should be realizable in an efficient manner.

For now, this is stated as an abstract guiding principle. Its actual dimensions and trade-offs need to be refined while evolving this specification.

## Related work

Many email server implementors have found it desirable to have one or more file formats for storing email in a file system even when the primary active email storage is more commonly a database.  Examples include {{PST}} files (Outlook), NSF (Notes), {{GoogleTakeout}}, Maildir, MBOX.  File formats are already used for interoperability in many cases even when not standardized.

This specification follows that pattern in order to build on these partial successes.  By standardizing one format, we expect to be able to satisfy use cases that are harder to satisfy with a plurality of formats, such as use cases for server-to-server transfer of email account data during account migrations.  Specifications that explain how to create these archives in different situations can refer to this specification.

# Approach

## Using JSON (mostly)

JSON is used in this spec for new metadata and for objects including contacts, tasks,  events and notes.  However, the Email Message Format {{RFC5322}} is used for email message content. Individual items are stored in individual files, which are referenced in collection metadata. Finally these JSON and other file formats are packaged and compressed together in a standard but flexible way.

Our rationale for using JSON to the extent reasonable:

* We envision an export format being used not just by developers of full IMAP servers but also by developers building task management systems, calendar systems that don't include email, etc.
* We should minimize requiring multiple libraries to parse different formats. If the Metadata is going to be in JSON, it would really help to have the item data in JSON.
* Personal data formats must be extensible and extensibility for JSON is well-understood.

Using JSON for all the data _except_  EML files was carefully considered.  EML files are rather specialized and more challenging to replace.  Much of email is not structured data but content and involves MIME.  EML is more likely to be a system's native data store, unlike VCARD and VTODO which are most commonly transformed for use in a relational data store for active use.  Finally, email signature implementations like S/MIME and OpenPGP would be less disrupted by keeping EML.

Information not covered by these existing file formats, but still necessary for migration or backup/restore of an email account, is packaged into JSON files. JSON structure and values are defined with CDDL {{RFC8610}}.  The JSON files for email folders and other collections contain references to individual resources by unique ID and filename.

## Approach to partial updates

Our use case requirements [above](use_cases) included some very common personal use cases that motivate exporting only a time-limited set of items, but retaining the ability to use that subset export to update a previously acquired or maintained snapshot.  These are partial updates - partial exports able to update a full copy.  Our approach is to define a version of the archive format that includes a subset of a repository's content, and additionally some change markers necessary to maintain consistency.

A partial-update export

* Contains new items just like a full export.
* Omits unchanged items from before the time cutoff.
* Does NOT list unchanged items in folder listings either.
* Allows updated items to be identified so they can replace previous versions
* Allows deleted items to be identified so they could be removed in the updated snapshot

The existing definitions for UIDs and 'updated' in JMAP and IMAP should make this quite possible. Also IMAP MODSEQs {{RFC7162}} can be used for flag changes.

## Approach to synchronization

Email and calendaring services appear to already do synchronization just fine, but this is via a client-server model.  The client drives the read and write requests until content is synchronized, using mostly UIDs and timestamps.

Archive and export formats aren't part of this client-server model, and the work to make server-to-server or peer-to-peer synchronization work perfectly is substantial (involving features such as version numbers or change logs -- features that aren't commonly standardized for the objects handled in this spec).  Still, there are some things possible with archive formats and the current object definitions that are sensible.  Our approach is to describe what is possible with the fields that exist, and mandate those fields be used, so that users aren't left with multiple locations for their data and no way to repeatedly synchronize them.

As an illustrative use case, let the user have contacts stored in one email service and also in one mobile device platform doing online backups.  The email platform creates contacts when the user emails new recipients, or receives contact information over email.  The mobile device platform synchronizes contact information from a phone.  The email service is not a client of the mobile device platform, nor is the mobile device platform a client of the email service, so client-to-server protocols cannot directly synchronize the data between these two services.  A user attempting to solve this by repeatedly importing contacts into one system from the other may find this works poorly - for example, it might create new contact objects over and over for the same contact data even if it is unchanged, and deleted objects may re-animate after being re-copied.

Both servers ought to allow exporting of contact data (along with any other data covered in this specification), including especially the UID and updated (timestamp) fields.   This would allow at least some sensible personal workflows or for 3rd party tools to make synchronization work better.

When importing contact data (along with any other data covered in this specification), a service needs to take note of the UID in the import, and use it as the UID for creating a new object, so that it may be later avoid being recreated. If the service importing already has the said UID, the service should compare 'updated' timestamps and use that to decide how to update the object with new values.  An object that hasn't changed since last imported should remain unchanged and not updated.

This approach to synchronization is imperfect.  Let the user have performed one synchronization by exporting from the email service and importing to the mobile device platform.  If the user updates a contact on the email service (e.g adding a street address) and the mobile platform also updates the contact (e.g. adding an avatar link), then the user attempts to repeat the synchronization, both services will have a new 'updated' timestamp on the same object UID, and the earlier of the two changes will get wiped out.  Nevertheless, a disciplined user can remember to only make changes on the email service and always copy them over to the mobile platform, and avoid many such lost updates.

Based on the approach described here, this specification standardizes some behavior for both exporters and importers, to maximize potential success.


# Solution Requirements

These technical requirements on the solution are intended to meet the goals above, and to add more specifics about how those goals are intended to be met with the architecture chosen.   This section does not attempt to translate the solution requirements into implementor requirements.

Folder format requirements

* can include partial results, showing only a subset of objects within the folder
* can include a human-readable representation of the meaning of that subset (e.g. a date filter, or recipient filter)

Email object format requirements

* can maintain full fidelity including preserving character sets, content transfer encoding of body parts and exact MIME structure

Compression and packaging of resources

* Servers can bundle resources together in different ways to be flexible in handling size and network limitations.  Servers must be able to choose optimal file size and organization of information within files.

Synchronization requirements

* Can see which items are identical in two systems, e.g. one system previously imported an item exported by the other.
* Can detect changes made since the last time an item was imported, in a way that supports replacing an older version previously synchronized with a newer version that has edits.


# File format

This section describes the file format of a personal data portability archive before packaging. The packaging of these files into a container is described in {{container-format}}.

PDPArchive in general consists of:

- A main metadata file ("archive.json")
- Top-level folders for each data type ("/mail")
- Subfolders mapping to actual collections of individual data items plus additional metadata files
- Contents of top-level and sub-folders are individual data items

The complete list of top-level folders with fixed names defined in this specification is

- "mail"
- "contacts"
- "calendars"
- "tasks"
- "blob"
- "notes"
- "mixed"

## Archive metadata file

The archive.json file consists of three main sections with metadata about the archive as exported, the dataset used, and the source of the data.

- archive: general information about the archive
- dataset: characteristics of the dataset itself
- datasource: meta-information about the dataset


| Key          | Description and requirements         |
| ------------ | ------------------- |
| archive/id   | Archive identifier, generated by archive generator, MUST be unique per logical archive  |
| archive/part         | Integer - for each part of a single logical export split into multiple archive files |
| archive/final         | Boolean, assumed to be 'false' except when explicitly 'true' |
| archive/name         | Human readable label |
| archive/note         | Note for human use and display (optional)                |
| archive/legal        | Legal desclaimer (optional)   |
| archive/timestamp    | Archive timestamp   |
| archive/version      | PDPA spec version e.g. "draft-ietf-mailmaint-pdparchive-03" or "RFCXXXXX"  |
| archive/generator    | Archive generator: software library or service name and optional version  |
| dataset/extent       | Extent of the archive (full, partial) |
| dataset/description  | Human readable description, containing e.g. date, folder, size (optional) |
| dataset/datatypes    | List of data types   |
| dataset/languagetag  | BCP 47 language tag for the dominant language in the dataset  |
| dataset/timezone     | IANA tz identifier for the dataset |
| datasource/service   | Information about the source service (id, url, ..) |
| datasource/account   | Information about the source account (id, type, ...) |

The value for `version` when this specification is finalized will be determined then and
should be placed here by the RFC Editor.


More formally:

~~~~~~~~~~
{::include ./schemas/archive-schema.json}
~~~~~~~~~~
{: #archive-schema title="General JSON Schema for archive.json"}



Example of archive.json (full export):

~~~~~~~~~~
{::include ./examples/archive.json}
~~~~~~~~~~
{: #archive-example title="A basic archive.json example"}

PDPArchive generators MUST use {{IJSON}} to more safely generate this and other
JSON outputs.


## Folder structure {#folder-structure}

Folder structure of source data is expressed in exported data using a
mirrored structure in the file system directory.
Folders hold archive metadata, folder metadata, item data and nested folders.
This makes an export that can reasonably (not necessarily "easily")
be navigated by a user interacting with their exported data via the file system.

* Folders can be nested.  Any kind of content here can be within nested folders.
  Support for IMAP/JMAP requires nested folders.

* Names of files do not have to be globally unique.   Indexes and folder contents listings
  can name files relatively to their location in the archive structure, which means that
  references may not be resolvable if that context is lost.

* Individual content items are individual files.  This may not always be the easiest choice for exporters who must generate a large number of files for individually small items (contrast to a JSON stream including all objects) but as an archive format, the individual files allow more clarity in individual handling, transactions and errors.

Example overall archive structure

~~~

archive.json
/mail/
    /Archive/
        folder.json
        m1.eml
        m2.eml
        m3.eml
        ...
    /Archive/2023/
        folder.json
        m1.eml
        m2.eml
        m3.eml
        ...
    /Archive/2024/
        folder.json
        m1.eml
        m2.eml
        m3.eml
        ..
    /INBOX/
        folder.json
        m1.eml
        m2.eml
        m3.eml
        ...
    /Sent Mail/
        folder.json
        m1.eml
        m2.eml
        ...
/contacts/
     contact1.json
     contact2.json
     ...
/calendars/
    /calendar2/
        calendar1.json
        event1.json
        event2.json
/sieve/
/blob/
    img.jpg
    ...
~~~


Folder structure in the export is generally meaningful; a collection in the export
represents a collection in the source data, and its contents represent the contents
in the source data.  Note the following exceptions, however:

* one-to-one mapping of exported collections to source collections will be common
  but large collections MAY be split across several archive files and thus be
  represented by several export collections that will be merged.

* Objects will commonly appear in their parent collection, but objects that appear in
  multiple collections (such as contacts, which can appear in multiple address books)
  appear in one exported collection and are referenced in the others.

When an explicit ID mechanism exists for indicating containers/collections, the
explicit ID mechanism takes precedence over folder nesting. Using
AddressBookIds in contacts data means the individual contact item may show up in
more than one AddressBook item.  The exporter can choose how to export contacts
to folders within the export, but it is RECOMMENDED that the exporter only include
one copy of a given item rather than one copy per collection it should appear in.
This precedence rule applies also to other kinds of data with collection IDs.

For example, a user might keep her sister Marianne's contact
information in both her "Favorites" and "Family" address books.  The exporter
places `marianne-dashwood.json` under only one of the two corresponding
folders in the export, rather than duplicating the file, because the
`addressBookIds` field on the contact itself -- not its location in the
export -- is what tells an importer which address books it belongs to.  See
{{folder-vs-collection-example}} for the full worked example.

Folders MUST be nested when the source data has nested folders.  A user mailbox
with nested folders cannot be accurately copied unless folder structure can also be copied.


### File and folder names {#file-and-folder-names}

Because filenames can be generated by the exporting server, it is always possible to generate non-colliding filenames.  Display names are NOT intended to be determined by file names, but instead by fields within each file.  Similarly, filenames are NOT intended to be globally unique IDs.

Mail folder names are defined in {{RFC9051}} (IMAP v4 rev2) with great freedom for servers.  Servers may or may not treat mailbox names as case sensitive.  Folder names may even include non-graphic characters, "%" and "\*". Hierarchy separators may even differ among IMAP servers although "/" is probably most common.

Since this specification is new, it is possible to be more constrained.  This specification only supports "/" as a folder separator.


### Folder metadata

Folders in the source data are represented by directories in the export.
Directory names are encoded in UTF-8.

Each folder's metadata is described by "folder.json", with the exception
of calendars and address books which are collections with mature interoperable
export formats already.

The name of the folder metadata file MUST be "folder.json".  This file has the following data:

| Attribute Name    | Type     | Mandatory? | Comment |
| ----------------- | :------: | ---------- | ------- |
| name | string | Yes | Unicode folder name shown to users; see {{synchronizing-mailbox-folders}} |
| allowed_keywords | array of strings (IMAP keywords) | No |PERMANENTFLAGS minus "\\*" {{IMAP4}}
| uid | string | SHOULD | Use OBJECTID from {{RFC8474}} or other id for non-mail
| last_uid | unsigned 32 bit integer | IMAP folders | Last UID assigned in the folder. It is UIDNEXT value minus 1 {{IMAP4}}|
| recent_uid | unsigned 32 bit integer | No | Lowest UID of a message with the \Recent flag {{IMAP4}}|
| uidvalidity | unsigned 32 bit integer | IMAP folders | UIDVALIDITY value {{IMAP4}}|
| is_subscribed | boolean | No | Is the folder subscribed? IMAP LSUB {{IMAP4}} or JMAP isSubscribed {{JMAP}} |
| deleted_at | string (timestamp) or null | No | Folder has been DELETED - this is a tombstone |
| myrights | string | No |See Section 3.5 of {{RFC4314}}. For example "rwiptsldaex"|
| highest_modseq | unsigned 64 bit integer | No |HIGHESTMODSEQ value {{RFC7162}}|
| special_use | string | No |{{RFC6154}} SPECIAL-USE value. E.g. "inbox", "sent", "drafts", "junk", etc.|
| sort_order |  | No |See Section 2, {{JMAP}}]|
| items | array of content item names and fields | Yes | Mapping from UIDs to files included in the archive|
| original_name | string | No |Original folder name (relative to its parent, if any) if the name can't be represented in filesystem, e.g. if it includes special characters|
| comment | string | No |Can include information about partial export or filter used in human readable UTF-8 text|
| removed | array of strings | No |List of items (UIDs) removed since the last export |

<<<<<<< HEAD
Fields marked "Email folders" are REQUIRED in folders that hold email (see {{email-export}}).
Folders of tasks or notes can leave those fields out, which is why the schema below requires only
name and items.
=======
A folder exported from an IMAP server SHOULD include the fields marked "IMAP
folders".  The schema does not depend on what kind of folder it is: a folder can
mix mail, tasks and notes, and messages can come from a source that has no IMAP
UIDs.  Instead, the IMAP UID fields go together.  A folder that has uidvalidity
MUST have last_uid, and the reverse.  A folder that has recent_uid or
highest_modseq MUST have uidvalidity, since those values mean nothing without it.
A folder without IMAP UIDs leaves all of them out, which is why the schema below
requires only name and items.
>>>>>>> main

The uid for a folder SHOULD be present.  For IMAP folders, this SHOULD be the OBJECTID defined by {{RFC8474}}.

Each entry in "items" describes one message or object file in the folder:

| Attribute Name    | Type     | Mandatory? | Comment |
| ----------------- | :------: | ---------- | ------- |
| uid | string | Yes | UID of the object in this folder.  |
| filename | string | Yes | Name of the file representing the object |
| flags | array of strings | For emails | IMAP flags and keywords {{IMAP4}} |
| received_at | string (timestamp) | When available | When the message arrived in the account: IMAP INTERNALDATE {{IMAP4}} or JMAP receivedAt {{JMAP}}, in UTC |
| email_id | string | When available | EMAILID {{RFC8474}} or JMAP Email id {{JMAP}} |

The "items" list is NOT intended to hold all kinds of properties for items.
It's intended to hold "uid" and "filename" to allow importing and synchronization.  When
the UID value is inside the object as well as in the folder.json listing (as will be
the case for JSCalendar or Note objects), it MUST be identical.

There are many more fields that could describe exported objects, including fields
that are important for indexing or display listing (like an email's subject line,
a contact's name or a task's due date).  All of these are stored within the
object file, not in the "items" list in the folder.json file.  Email poses three exceptions:
flags, received_at and email_id.  If exporting implementations find there are additional values
that are very useful in the "items" list they MAY include those values, but this is
discouraged especially for object models that have their own approaches for extension fields.
Importers MUST NOT reject imported data that contains additional fields in items objects,
as additional unrecognized fields here are considered safe to ignore.


In an incremental update, a folder can have removed items and be deleted itself in the time
period elapsed, so the export could list removed items and at the same time be a tombstone folder.
A full archive or snapshot SHOULD NOT include deleted folders with the deleted_at value.

The folder.json format can be defined generally as follows.  Note that this
covers folders containing tasks, notes or emails, so the fields that
are specific to IMAP folders are not required.  The folder.json format is NOT
used for calendars or address books, which already have their own JSON format defined.

~~~~~~~~~~
{::include ./schemas/folder-schema.json}
~~~~~~~~~~
{: #folder-schema title="General JSON Schema for folder.json"}



Example of folder.json (full export):

~~~~~~~~~~
{::include ./examples/folder.json}
~~~~~~~~~~
{: #example1 title="A basic folder.json example"}


UIDs SHOULD always be strings.  This allows systems with UIDs that are not
integers to export and synchronize data reliably.  IMAP UIDs can always be
converted back to integers.

Example of folder.json that shows incremental changes from the previous export shown above.
In this example 2 messages with UIDs 3 and 15 were removed. Message with UID 1 has updated
flags. Several new messages were added, some of them are with flags set.

~~~
{::include ./examples/folder-incremental.json}
~~~
{: #example2 title="A folder.json example with incremental changes"}


Finally, to show an example containing no IMAP content but also meets schema
requirements:

~~~
{::include ./examples/folder-tasks.json}
~~~
{: #example-folder-tasks title="A folder.json example with incremental changes"}


## Data formats

### Email {#email-export}


Each IMAP/JMAP folder is represented as subdirectory under "mail" directory. For
example, the folder INBOX would be represented as "mail/INBOX", and the
folder "Archive/2024/2024-12" would be represented
as "mail/Archive/2024/2024-12".

Individual emails are exported in EML format.

The folder.json file contains additional properties for compatibility
with IMAP: allowed_keywords, last_uid, recent_uid etc.
In folder.json lists including email items, email exporters MUST include
the "flags" value for each email archived as an EML file that has flags.  The
"flags" value MAY be omitted if empty.

Exporters SHOULD include received_at when the source system records it.  The
Date header field of the message is not a substitute: the sender sets it, and it
can be wrong or forged.  Clients sort and search by the received date, so losing
it changes how an account looks after a move.

Exporters SHOULD include email_id when the source system assigns one.  Items with
the same email_id in the same archive are copies of one message, whether in one
folder or several.  An importer that can keep one message in several folders
SHOULD import it once and link it into each folder.  When email_id is absent, an
importer MAY treat byte-identical files as one message, but that is a guess:
two distinct messages can be byte-identical, and copies of one message can differ
if the server changed header fields when delivering the second copy.


### Contacts

{{vCard}} has long been the basis for address book and contact data representation in
structured data files.  The specifications for {{JSContact}} and JMAP for Contacts {{RFC9610}}
do a bunch of the work to explain how to do this in JSON, and in particular RFC9610 explains
how to express references between objects (e.g. an address book and a contact in that address
book) which is useful for a full export that can have its references reconstructed.  This section
explains how to use the fields and structures of those specifications within a PDP Archive export.

#### Individual Contact Items

Individual contact items build on {{RFC9610}} and {{JSContact}} which build on {{vCard}}.

* The `@type` property should be "Card" because {{JSContact}} uses a value
of "Card" for @type and registers that in https://www.iana.org/assignments/jscontact/jscontact.xhtml.
JMAP for Contacts uses "ContactCard" and registers that in
https://www.iana.org/assignments/jmap/jmap.xhtml but does not use that as a `@type` value directly.
* The `rev` property defined in {{vCard}}, which is not included in {{JSContact}},
may already be available in implementations.  It MAY also be included as a field on a contact,
in which case it is a simple value field holding a timestamp.

When a Card is exported as a standalone Contact item in PDP Archive, it MUST meet
an extended schema, compared to other contexts where JSON Card data may be found.
Unique `uid` and `updated` MUST be included.  This specification extends
the base schema (see {{contact-schema-appendix}}) to require `uid`, `updated`, and a
non-empty `addressBookIds`.

~~~
{::include ./schemas/pdpa-contact-schema.json}
~~~
{: #pdpa-contact-schema title="Schema for a standalone PDPArchive Contact item, extending the base Card schema"}

Synchronization requirements for the `updated` and `uid` values apply to Contact items too (see {{uid-updated}}).
Cards can also have an `id` value; nevertheless `uid` is required by this specification
for consistency of identifying different kinds of objects.  See also how {{RFC9610}} contrasts
`id` with `uid`.

A contact can be exported in a file with an arbitrary name
using a limited set of characters suitable for interoperability across filesystems.

For example, a file called 'contact1.json' could contain:

~~~
{::include ./examples/contact.json}
~~~
{: #example3 title="A contact example called contact1.json in the export"}


For clarity, this example includes:
* How a card can reference address books which are exported as separate files in the overall export
* How a card can reference other cards using `relatedTo`
* A card can contain arbitrary notes - those are not necessarily exported as separate files even
though notes are also an object that can be included as individual files in a PDPArchive export.



Because a ContactCard item can reference an AddressBook item, if a system exports contacts
belonging to address books it SHOULD also export the referenced AddressBook objects.  Likewise,
it SHOULD export the other ContactCard objects that are referenced in the 'relatedTo' field.
A permission or scope inconsistency would be one reason why the exporting system would not do so.
For example, if the user chose to export only a public address book containing the "John Doe"
contact, and not the private "Wedding guests" address book that John Doe also belonged to,
then the private address book would either appear as an unresolvable ID or be cleaned up
so that it didn't appear (implementor's choice).  Likewise, when "John Doe" is exported
as part of a single address book export, but the `friend` relation in `relatedTo` is not
exported because they're not in the same address book, the `relatedTo` value may be included
in the export even if not resolvable by some users of the export file.


#### Group Contact Items

Group contact items also refer to other contact items.  A file with an arbitrary name like "contact2.json"
could include:


~~~
{::include ./examples/group-contact.json}
~~~
{: #example4 title="A group contact file example in the export as contact2.json"}


As with individual ContactCard items referencing objects that are not exported at the same time,
a group contact can contain references that are not resolvable within the export.  If the user
chooses to export all address books then presumably the "The Doe family" group members can
all be found somewhere in the export, but if they export only the address book containing
"The Doe family" group and not the address books containing individual members, those IDs
would not be found in the export.



### Using RFC9610 address book objects

The {{vCard}} specifications never defined a representation for address books.  Nor did
{{JSContact}}.  JMAP for Contacts {{RFC9610}} does.  Its model is clearly that of
non-exclusive collection membership: a Contact item may appear with the same UID in multiple
Address Books, and if the Contact item with that UID is updated in one it is updated in the other
also.

Individual address book objects are returned in JMAP protocol messages with protocol wrappers.
It is the items inside the "list" element inside "AddressBook/get" that are nearly ready to
be represented as individual files in a PDPArchive. However, some things are missing:
* `uid` is called 'id' in JMAP for Contacts but this specification REQUIRES `uid`.
* `updated` is required
* The `@type` of AddressBook should be included within the data

In the schema below, `myRights` (camelCase) is a JSON object with named boolean fields, unlike the IMAP `myrights` property which is a compact string of right-characters (e.g. `"rwiptsld"`).

~~~
{::include ./schemas/address-book-schema.json}
~~~
{: #address-book-schema title="Schema for address book objects"}


This example copies the examples in {{RFC9610}} so that interoperability between this spec and that one
is clear.

A file with an arbitrary name like address-book1.json would contain:

~~~
{::include ./examples/address-book1.json}
~~~
{: #example5 title="An address book file example"}


address-book2.json would contain:

~~~
{::include ./examples/address-book2.json}
~~~
{: #example6 title="Another address book file example"}



Note that the first example includes a `shareWith` value, showing that the user's AddressBook has been
shared with in this case one other principal with the id "3f1502e0-63fe-4335-9ff3-e739c188f5dd".
This information can be exported and may be quite useful in case of backup/restore use cases.
However, it may not be useful in other administrative domains where the same concept of principals
does not allow the Principal ID to be resolved against the correct account.  In any case, the
object referred to by this Principal ID is not itself given representation in the PDP Archive export.

See also {{security-considerations}} on trusting sharing information in exported
data.


### Calendar events and tasks

{{JSCalendar}} is the basis for representing events and tasks in JSON.
This section explains how to export individual events and tasks within an archive.
JMAP for Calendars ({{JMAPCalendars}})
does provide some additional considerations when producing calendar data from a JMAP
system or to be consumed by a JMAP system, so it is also a normative reference.

Note on  {{CalDAV}} compatibility: Although CalDAV servers are fairly common, they support the
older VEVENT and VTODO syntax.  This specification requires the JSCalendar syntax instead.
Either way, a server building a personal data archive is likely transforming an internal
implementation-specific relational data format to an export format.

Note on ETag: CalDAV servers use the event's UID to identify the same object, and use ETags
to identify changed events, so that a CalDAV client may make sure it has the version a
server has before it updates an item, solving the lost-update problem.  Since this
specification doesn't attempt to solve the lost-update problem as well as client-server
protocols can, and since JSCalendar does not include the ETag of a calendar event in any way,
this specification does not include any requirements for ETags.

Notes on specific fields:

* The globally unique `uid` property is mandatory in JSCalendar and MUST be included.
See Section 1.4.1 of {{JMAPCalendars}} for when the `uid` property can appear the same for
multiple recurrences of the same underlying event.
* The `updated` property is mandatory in JSCalendar and MUST be included.
* The `sequence` value is optional in JSCalendar but SHOULD be included if available.
* The `@type` property for one of these items MUST be "Event" or "Task".  JSCalendar
Groups are out of scope; see {{out-of-scope}}.
* Recurrence rules SHOULD be fully exported, unless it's clear from the use case
or user request that the
destination for the data wants expanded recurrences within a specific time period.
* The `calendarIds` field defined in JMAP Calendars is REQUIRED in order to match up
events to the calendar they are supposed to appear in.  As with `addressBookIds` for
contacts, this explicit ID mechanism takes precedence over any folder nesting in the
export; see {{folder-structure}}.

~~~
{::include ./schemas/event-schema.json}
~~~
{: #event-schema title="Schema for events"}


For example, a file called event1.json could contain:

~~~
{::include ./examples/event1.json}
~~~
{: #example-event1 title="Event example"}


The event object includes a calendarIds property, which links it to the calendar
collections it belongs to.

### Calendar Collection Items

Calendar collection items are built using JMAP for Calendars ({{JMAPCalendars}}).

If a system exports events belonging to calendars, it SHOULD also export the referenced Calendar objects.

`myRights` uses the same JSON object structure as in the Address Book schema, but the set of rights is defined by JMAP Calendars rather than JMAP Contacts, so the property names differ.

~~~
{::include ./schemas/calendar-schema.json}
~~~
{: #calendar-schema title="Schema for calendar collections"}

A file with an arbitrary name, such as calendar1.json, in a directory (e.g., /calendars/calendar2/) would contain the calendar's metadata:


~~~
{::include ./examples/calendar1.json}
~~~
{: #calendar1 title="Calendar example"}


The `uid` value here corresponds to the ID used in the calendarIds property of the individual event item.

### Tasks

Tasks are exported into a top-level folder called "tasks" if they come from source
data collections that can only contain tasks.

Task objects are defined by {{JSCalendar}} using the "Task" object type.
As with events, tasks MUST include the uid and updated fields to support synchronization.

~~~
{::include ./schemas/task-schema.json}
~~~
{: #task-schema title="Schema for tasks"}

For example, a file called task1.json could contain:

~~~
{::include ./examples/task1.json}
~~~
{: #task1 title="Task example"}




### Notes

Notes are simple, free-form text or documents, typically attached to a task,
contact, or event, or kept standalone (e.g. a personal notebook). VJournal,
first defined in {{iCalendar}} and also used by {{CalDAV}}, was not carried
forward into {{JSCalendar}} (see https://jmap.io/spec-calendars.html), so
there is no existing JSON format for notes to build on.

This specification therefore defines a minimal, PDPArchive-specific Note
schema, following the same `uid`/`updated` conventions used elsewhere for
synchronization (see {{uid-updated}}).

~~~
{::include ./schemas/note-schema.json}
~~~
{: #note-schema title="Schema for notes"}

For example, a file called note1.json could contain:

~~~
{::include ./examples/note1.json}
~~~
{: #example-note1 title="Note example"}

The `contentType` field indicates how to interpret `body`; if `contentType` is absent, `body` is plain text. An exporter that only has an HTML-formatted note SHOULD set `contentType` to "text/html" rather than attempt a lossy conversion to plain text.

A note that has attachments can reference them using `links` (see {{files-attachments}}).

### Attachments {#files-attachments}

An attachment MAY be stored as a separate file with the filename used as the `blobId`,
as opposed to inline or referenced externally.  This section explains how to
handle enclosed or included attachments that are not inline.

This proposal follows the lead of {{JMAPCalendars}}, using the `links` field on
objects that have attachments.  The `links` field holds Link Objects, defined
in {{JSCalendar}}, which uses `href` and requires a URI value. Using `href` is problematic: it is defined
to have a URI value, but no commonly used URI supports partial
local file paths or unique file names.  The {{JMAPCalendars}} spec, to deal with this,
adds `blobId` to identify the attachment.  This can work OK in a structured file export,
because it is possible for software importing or working with the export files to look
through the various sub-directories until it finds the file named with the exact `blobId` value.
Although this pattern is copied from JMAP, it should not be necessary to implement JMAP to
assign blobs a blobId that is unique within an export, and use that blobId value in link object
data.

The `blobId` values assigned MUST be unique across the export.

The location of attachments within folders or sub-folders in the export is defined
by the exporting service.  Software generating PDPArchives MAY put attachments in a
single folder, multiple folders, or nested folders. Software importing or interpreting
PDPArchives MUST be prepared to search through the archive folders to find the correct
attachment with matching blobId name.

NOTE: This offers no explicit support for exported files that are standalone and
not attachments.  While those kinds of files could always just be part of the export, there's nothing
in this specification to say where those would be listed or what role they would serve.

The Link object is shared by the Note, Task, and Event schemas ({{note-schema}}, {{task-schema}}, {{event-schema}}), so it is defined once here:

~~~
{::include ./schemas/link-schema.json}
~~~
{: #link-schema title="Schema for Link objects (attachments and references)"}

If the value of "rel" for the link object is "enclosure", then the attachment SHOULD
be included in the PDPArchive. If the value of "rel" is another value, the target
or attachment MAY be included in the PDPArchive export.

### Additional top-level folders

In addition to the top-level folders "mail", "tasks" etc, other top-level folders
MAY be included in an export.  New top-level folders are intended to be used by
extensions to the standard.

TODO- IANA registry for additional top-level folder names

### Mixed content folders

Mixed content folders MUST NOT be at the top level but inside a
"mixed" top-level folder.  A source that routinely combines tasks and notes inside
project folders might export all its data to directories and files under the "mixed"
top-level folder.  It is possible for the source to export only one object type
in a mixed folder. For example a folder containing only notes might appear in the "mixed"
top-level folder if the source would be capable of also including tasks; this
conveys that the next time this folder is exported it might have
new objects that aren't all the same type.

Interoperability may be challenging between systems that offer mixed content folders
and those that do not.  In particular, if PDPArchive is extended, mixed folders might
contain object types beyond what is defined in this specification.

### Out of Scope {#out-of-scope}

Groups as defined in JSCalendar are NOT part of this archive format.  Groups in JSCalendar can combine events and tasks in a container.  This specification, for consistency and simplicity, uses folders and requires individual objects to be in separate files.

VFREEBUSY objects are not part of this archive format.  Calendar software can calculate freebusy time from event data.  Use cases that are not satisfied by this limitation could extend this archive format but understanding what it means to backup, restore, export or import freebusy data would need to be fleshed out.

VTIMEZONE objects are not part of this archive format.  Timezones are more
likely to be system objects referred to by calendar objects in modern calendar
systems, than personal data.  If there are use cases for timezones as personal
data, this specification can be extended to explain how that would work.

## Container format {#container-format}

A collection of PDPArchive files and collections
is packaged as one or more archive files in the pax interchange
format defined in the "pax" utility section of {{POSIX}}.

The pax format is an extension of the older ustar format, also defined in
{{POSIX}}.  A pax archive is a ustar archive in which some entries are
preceded by an extended header carrying additional attributes, including
internationalizable path names and size metadata.  Tools that support ustar but not pax
generally extract an unrecognized extended header as an extra small file
rather than failing. Exporters MUST use the pax format.  Thus, the container
downloaded via a GUI would likely have the '.tar' file extension.

Archive entries in the container MUST be regular files or directories.  Exporters MUST NOT
include symbolic links, hard links, device files, or other special entry types.

Entry names are the file paths described in {{folder-structure}}, using "/" as
the separator.  Entry names MUST be valid UTF-8, MUST NOT be absolute paths,
MUST NOT contain "." or ".." path segments, and MUST be unique within an
archive file.  Because exporters generate file names (see
{{file-and-folder-names}}), they can always meet these requirements.

Names that are distinct in the archive can still collide when extracted.
Many file systems are case-insensitive, so "Inbox" and "INBOX" become the
same file.  Some file systems also normalize Unicode, so names that differ
only in normalization form (for example, "é" as one precomposed character
versus "e" plus a combining accent) can also map to the same file.  Exporters
MUST attempt to generate names that remain distinct under case folding and Unicode
normalization.  Since file names in the archive are under the control of
the exporter, even similar collections like "Nowhere" and "nowHere"
can be made distinct in the archive, by exporting one of them as
"nowhere-2".  Note also that some end-user file systems reject a small list of
names like "NUL", so exporters are RECOMMENDED to choose a broadly
interoperable file name for the object (with the understanding that it's hard
to make a complete cross-system list of forbidden file names).  In either case, the object's
case-sensitive display name of "nowHere" or "NUL" can be in the folder.json metadata.

Importers SHOULD reject an archive containing duplicate named items rather than
losing one of the items as the importer processes the archive.

An exporter MAY split one export into several archive files, for example to
stay under file size limits or to reduce the cost of a failed download.  Each
archive file MUST be complete and independently readable.  Each part MUST carry
its own archive.json, identical except for an incrementing "part" value (starting
from 1) and "final" value.  Unique naming applies to the combination of all files
in one logical archive (although note that if a very large folder is split
into multiple export packages, it MAY have the same name in both packages).
Every part that contains a folder's directory MUST include that folder's
folder.json, even if the part holds none of the folder's own items and
contains the directory only because a sub-folder is there.  Each copy of
folder.json lists only the items in its own part; all its other fields MUST
be identical across parts.  See {{split-folder-example}}.

Very large folders MAY be split across multiple archive files.  To accomplish this:

* Use the same 'uid' in folder metadata - this is the primary way that collections
  in multiple archive should be understood to hold additional items from the
  same source folders.  Exporters MUST use folder UID if splitting folders between
  archive files.
* Folder metadata (uid, uidvalidity, last_uid, etc) MUST be consistent.
* In particular, the 'removed' list MUST be duplicated in each copy of the folder metadata.
* Importers MUST merge folders split across multiple archive files, rather than
  duplicate.

An archive file MAY be compressed as a whole with gzip {{RFC1952}} or
Zstandard {{RFC8878}}, or left uncompressed.  No other compression is defined
by this specification.  The choice between these is left to the user (for
example, in a GUI-driven download) or to protocol negotiation defined
elsewhere.  Importers MUST accept uncompressed archives and gzip-compressed
archives, and SHOULD accept Zstandard-compressed archives.  Exporters SHOULD
use the ".tar.gz" and ".tar.zst" file extensions for gzip-compressed and
Zstandard-compressed archives respectively.

Other specifications MAY extend this specification to require or permit
different container or compression formats.  Unless otherwise specified,
the contents of the archive (the
metadata files, folder structure, and data formats defined in this document)
remain the same no matter which container is used.  An extending
specification needs to say how a recipient recognizes the format in use, such
as by media type or file extension.

## Synchronization requirements

This section describes the requirements to achieve repeated one-way synchronization via export/import operations between software by different vendors. While limited, this still provides better functionality than what many end-users experience with their groupware software and services today.

Supporting _repeated_ synchronization means that the export from system A and import to system B can happen over and over again without needlessly duplicating items.  Supporting _one-way_ synchronization means that changes in the system with the exporter role propagate reliably to the system with the importer role, but not in the reverse direction.   Some of the constraints here arise from the fact that the two systems may not directly connect, and the import may be time-delayed from the export.

This limited solution for export/import sync may also be used for more direct system-to-system transfers such as service-to-service data transfers, repeated data access requests or data migrations, although some of those use cases could be solved much better with direct negotiation of features.

### Always include 'uid' and 'updated' {#uid-updated}

These requirements apply to {{JSContact}}, JSTask and {{JSCalendar}} objects when exported or imported using the formats in this specification, because these all have 'uid' and 'updated' values.

Requirements:

* exporters MUST include the UID and updated fields.
* The 'updated' field MUST be exported in UTC and interpreted in UTC.  Accurate system time is important.
* importers MUST use the UID in an imported object, if the importer is creating a new object, rather than invent a new UID.
* importers MUST search for existing objects with the same UID, and if the object in storage is _similar enough_  (see Note below) to the import data, the importer SHOULD NOT change the object and MUST NOT update its 'updated' timestamp.

Recommendations:

* Importers SHOULD use caution with fields that are system-updated, especially frequently updated.  Such fields SHOULD NOT change the value of 'updated' that is exported or used to decide whether to update an object during an import operation. See note below on 'updated'.
* Importers SHOULD apply common sense in updating internal or implementation-specific fields.  This specification does not require the importer to include, omit, handle or disregard values for fields that it believes are internally-generated or implementation-specific.  For example, a system in the role of exporter might export an event object with a video-conference room ID in a custom field.  It can decide that it is sensible to export that value as a URL for external use.  Later, the same system or one with code written for compatibility could import that event with the video-conference URL, and it would be sensible to avoid overwriting its own knowledge of the room ID with the URL.
* When importing a _changed_ or _new_ object with a UID and 'updated' value, the importer SHOULD set the 'updated' value to the one imported. Thus, if a Contact is updated on Jan 1, exported on Jan 2 and imported on Jan 3, the new or updated imported contact would show an 'updated' value of Jan 1.

Note on _similar enough_: This specification requires nuance in order to allow both reasonably consistent synchronization and reasonable behavior in a wide variety of use cases and implementations.  The language above is intended to give implementors both guidance and wiggle room.  For example, the importer could convert a DTSTART time from UTC to the user's local time and save it as the displayed start time. Later, re-importing the same object with the same UID, the importing code could be smart enough to realize that the time hasn't _actually_ changed, and avoid changing the 'updated' timestamp or creating a conflicting event.  This logic could be implemented by saving separate fields (imported time vs display time), by keeping a log of updates (log entry stating that the system auto-converted start time from X to Y), or by other clever algorithms. Thus, the clever implementation can avoid the appearance of an object that changes every time the calendar is synchronized.

Note on _updated_: The definition of 'updated' in {{JSContact}} is not rigorous or nuanced. "when the data in the Card was last modified" could refer to several instances of the card -- its internal implementation, its representation in an email share, its representation in an HTTP GET response ({{CardDAV}}).   It's not specified whether 'updated' is the same as REV in {{vCard}}, which is defined differently.  Neither definition explicitly covers vendor-specific fields.  Thus, this specification makes additional recommendations for handling 'updated':

* The value of 'updated' SHOULD only change when two conditions hold: the end-user makes a decision to change a value of a user-visible field, AND the export of the JSContact shows a different value.
* Thus, non-user-visible fields like 'version' could be changed without causing the 'updated' value to change.  A value such as 'language' could be set without changing 'updated' (if an implementation infers the language tag and begins to include 'fr-CA' as the language value in exports instead of no language, nevertheless this doesn't change the user-visible content).
* If implementations need to manage the synchronization of vendor-specific fields, a vendor-specific field like 'example.com:updated' can be used rather than affect the user-visible synchronization made possible by 'updated'. Implementations could possibly also handle 'updated' differently when used for export/import using the formats in this specification, than when the same field is handled in other code paths.

We recognize that this understanding of 'updated' is highly judgement-dependent. The same field can change in one way and cause a change to 'updated' and in another way may not (the example of server inferring the language is 'fr-CA' vs the user explicitly setting it).  It is likely to be frustrating to protocol designers and implementors (as it is to the authors of this specification) that the definition is so wobbly.  We'd love to know of better solutions that work with the status quo.

#### Synchronizing from and to CalDAV servers

 {{CalDAV}} uses URLs, ETags and UIDs for synchronizing changes between two systems reliably, but it relies upon client-server architecture, where the server is the "source of truth" and the client must manage its local history and decide which things to update from the server and which things to tell the server to update.  If a user is setting up synchronization or an implementor is building a system that involves synchronization, it may be best to use CalDAV if that is a feasible solution.

Nevertheless, we believe some of the use cases in our
[use case section](use_cases) motivate not only including calendar data from CalDAV servers in these
archives for backup purposes, but also for partial updates.  An export from a
CalDAV server can follow all the requirements of this specification, and will
in fact be more limited (for example, CalDAV does not allow events to appear
in multiple calendars, while this export format does).


### Synchronizing mailbox folders {#synchronizing-mailbox-folders}

Because servers may differ in which characters they support in folder names,
how many levels deep folders may be created, and even in what separator character
is used to indicate folder hierarchy, difficulties in synchronizing folder
names will definitely arise.  If an exporter encounters folder names that are
not likely to be widely supported in other systems, it SHOULD translate those
for export using a consistent mapping algorithm, such that the folder has the same
mapped name every time it is exported.  The goal is to choose a mapping
that allows another system importing the data repeated to recognize foldrs it has
imported before.  A reversible mapping would also help the exporter be able to
import its own data if necessary, without duplicating folders erroneously.

Systems that support mailbox IDs MUST include them in exports.  Systems that do not
(though it's strongly encouraged) SHOULD use the full mailbox name as the unique
identifier value.

Systems importing data in order to port a user's account to a new service MUST preserve
the nesting structure of folders.  Other kinds of importers may not preserve folder
structure (for example, mail may be imported into a database for searching, for
legal discovery purposes, or for compliance records and these databases need not
maintain folder nesting).

The directory name and the "name" value in metadata MAY be different.  Exporters use the metadata name
to hold the value shown to users, whereas the name may be escaped or disambiguated or
otherwise changed to meet file system naming limitations and the requirements of this
specification.

### Synchronizing files and attachments

`blobId` values (see {{files-attachments}}) SHOULD remain stable across repeated exports of the same underlying binary content, so that importers can recognize an attachment they have already synchronized and avoid re-transferring it. This mirrors the `uid` stability requirement in {{uid-updated}}, applied to attachments and their `blobId`.

# Implementation status

< RFC Editor: before publication please remove this section and the reference to {{RFC7942}} >

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in {{RFC7942}}. The description of implementations in this section is intended to assist the IETF in its decision processes in progressing drafts to RFCs. Please note that the listing of any individual implementation here does not imply endorsement by the IETF. Furthermore, no effort has been spent to verify the information presented here that was supplied by IETF contributors. This is not intended as, and must not be construed to be, a catalog of available implementations or their features. Readers are advised to note that other implementations may exist.

According to {{RFC7942}}, "this will allow reviewers and working groups to assign due consideration to documents that have the benefit of running code, which may serve as evidence of valuable experimentation and feedback that have made the implemented protocols more mature. It is up to the individual working groups to use this information as they see fit".


# Security Considerations {#security-considerations}

Privacy of personal information is important, and an archive can provide a
convenient way to exfiltrate large amounts of private data.  Several cautions
and remediations are advised below.  In addition some protections are REQUIRED:

* A producer of PDPArchive exports MUST conform with {{IJSON}} requirements.

Authors of protocols or other standards that are defined to create PDPArchive
exports or gate access to PDPArchive exports (such as JMAP or CalDAV extensions
or OAuth scopes) will have to consider appropriate privacy and authorization
protections specific to their purpose and context.

## Threat model

Making something convenient is often great for users, but also often creates an
attractive target for attackers.  Even if a service does not experience
organized attacks at one point, convenience and time may lead to coordinated
attacks.

Large amounts of information also create risks just by aggregating.  With a
large amount of information, correlating to discover private information not
directly in the export may be possible.  In particular, these personal data
exports contain PII - information about people invited to meetings or in address
books - who did not consent to an export.

Many attacks involve gaining account access. Others do not require taking
control of the account but instead rely on deceiving the account holder or
authorized agent.

Access controls implemented at the data source might not transfer reliably with
the data.  Access controls may be implied by `shareWith` or by roles and
participation status data that is part of this export, or be provided in custom
fields extending these formats.  An importing service should note whether it is
making decisions to allow access based on trusted role or access information
provided during an import, or untrusted (could be tampered with, including by
the user providing an upload).

Data retention rules that services or organizations attempt to follow may find
that extra copies of exported data violate those rules.

## Suggested privacy protections

It is not expected that services would implement all of these mitigations and
partial protections at all times, but consider the applicability for each
situation.

* Use appropriate authentication and authorization.  In addition, services might
ask for a quick reconfirmation of identity, authentication or authorization
before sending new private data.  The service might ask for a password to
be re-entered, a one-time-password to be provided, or email re-confirmed.

* Services might notify or inform users of significant data access.  Some
existing platforms send an email to the account to make sure that the account
holder knows of the transfer.  A history of data transfers might be available in
account information.

* Transport encryption is advised when sending archive files.

* A service may encrypt an archive file intended for download, using existing
password/encryption approaches, such as a ZIP archive encrypted with AES-256
{{ZIPAES}} (a convention with broad tool support).  The service may use a
side-channel to communicate with the account owner or ask them to choose a
password when setting up the export.

* If interacting directly with the user, either because the user has initiated
an export or has been prompted to approve one via flows like OAuth, the service
may provide GUI to offer filtering personal data before exporting.  For example,
a user authorizing transfer of a photo album may be offered a chance to filter
out document scans. Because email is routinely used to send password reset links
or login links, email is especially vulnerable to accidental export of more
sensitive data/access than was intended.

* Verify the identity of third-party data requestors.  This can be applied if
there are any third-party data request mechanisms outside the scope of
PDPArchive, implemented for example with GUI to generate authorization keys or
capability URLs, and then providing those keys/URLs to a third-party in
configuration data or third-party GUI.  Source services routinely check for
impersonation through third-party API keys and vetting processes to obtain those
keys.

* Exporters should be wary of deserializers, especially generic object
deserializers.  Fields to be exported should be specified or allow-listed rather
than default to export.  Exporters should take extra care not to export
credentials, access tokens, or other secrets.

## Considerations for importers

Software importing data have rather different considerations than exporters, but
these also matter to security and privacy.

* Importing services should consider appropriate safety checking before handling
JSON files.  Differences in JSON parsing (such as how to handle multiple
instances of the same key in the same location) can open avenues to "smuggling"
bugs.  An export that does not meet {{IJSON}} requirements MAY be rejected.

* Importing services handling cross-references should scope these
cross-references within the appropriate folder context.  Other cross-referencing
risks should be considered, such as references that trigger fetching new content
over the network, or using relative paths improperly.

* Importers may be vulnerable to resource exhaustion through mechanisms like
unbounded calendar recurrence expansion or oversized inline data.  Archive and
compression logic could also introduce resource exhaustion, and importers should
consider total decompressed size, entry count, and per-entry size while
implementing archive and compression handling.

* Generic object polymorphic deserialization can be a code-execution bug vector.

* Checking the size of blobs and attachments against their metadata might be
useful.

* Keep IDs as strings rather than convert to numbers.

* Importers MUST validate archive entry names before writing them to a file
  system, rejecting absolute paths, ".." segments, and entry types other than
  regular files and directories, to protect against path traversal.

* Importers MUST NOT apply mode bits, ownership, extended attributes, or
  access control lists (ACLs) from the archive, and MUST create files with the
  importer's own defaults.

## Other

Exporting services should plan for appropriate throttling to protect their own
resources.  Though the exact protocols by which third parties or users may
request exports are undefined in this specification, download/export links in
Web pages may lead to large amounts of traffic that need management.



--- back

# Base Contact Schema {#contact-schema-appendix}

A JSContact Card is not always exported as a standalone PDPArchive Contact item.  The same
Card structure is sometimes found embedded within another object (for example, a domain name registration record) and in that context it has neither
a globally unique `uid` nor an `addressBookIds` value.  For that reason this specification defines a base
Card schema intended to be consistent with JSContact in broader contexts.

~~~
{::include ./schemas/contact-schema.json}
~~~
{: #contact-schema title="Base schema for a JSContact Card"}

The PDPArchive Contact item schema in {{pdpa-contact-schema}} extends this base schema.

# Extended Example: Folder Nesting vs. Collection IDs {#folder-vs-collection-example}

{{folder-structure}} explains that when an explicit ID mechanism exists for
indicating containers or collections, that mechanism takes precedence over
folder nesting in the export.  This appendix works through a full example of
that principle using `addressBookIds`.

Suppose Elinor keeps her sister's contact information in
both her "Favorites" and "Family" address books.  The exporter places
`marianne-dashwood.json` under only one of the two corresponding folders in
the export -- it does not also create a duplicate copy under the other:

~~~
/contacts/
    favorites.json
    family.json
    Family/
        marianne-dashwood.json
~~~
{: #example-addressbook-precedence-tree title="One physical file for a contact that belongs to two address books"}

The two AddressBook objects are flat files; their `uid` values, not their
location in the export, are what matters:

~~~
{::include ./examples/favorites.json}
~~~
{: #example-addressbook-favorites title="favorites.json"}

~~~
{::include ./examples/family.json}
~~~
{: #example-addressbook-family title="family.json"}

Marianne's contact item declares membership in both address books via
`addressBookIds`, regardless of which single folder holds the file:

~~~
{::include ./examples/marianne-dashwood.json}
~~~
{: #example-addressbook-precedence-contact title="Family/marianne-dashwood.json"}

An importer MUST NOT infer that Marianne belongs only to "Family" because
that's where her file happens to live; it MUST add her to both address books
indicated by `addressBookIds` if it maintains address books.

# Extended Example: A Mail Folder Split Across Parts {#split-folder-example}

{{container-format}} allows an exporter to split one export into several
archive files.  This appendix shows how a nested mail folder is represented
when its contents span two parts.

Suppose the mailbox has a folder "Archive" holding 50 messages, and a
sub-folder "Archive/2024" holding 80,000 messages.  The exporter puts all of
"Archive" and the first 40,000 messages of "Archive/2024" in part 1, and the
remaining messages of "Archive/2024" in part 2:

~~~
Part 1                             Part 2
archive.json  ("part": 1)          archive.json  ("part": 2)
mail/                              mail/
    Archive/                           Archive/
        folder.json                        folder.json
        m1.eml                             2024/
        ...                                    folder.json
        m50.eml                                m40001.eml
        2024/                                  ...
            folder.json                        m80000.eml
            m1.eml
            ...
            m40000.eml
~~~
{: #example-split-folder-tree title="One logical archive split into two parts"}

Part 2 contains the directory `mail/Archive/` only because the path to
`mail/Archive/2024/` passes through it; none of the messages in "Archive"
itself are in part 2.  Part 2 still includes `mail/Archive/folder.json`.
Without it, an importer reading part 2 alone would find a directory for a
folder whose metadata is missing, and could not create the "Archive" folder
correctly if part 2 were processed first.

The two copies of `mail/Archive/folder.json` are identical except for
`items`.  In part 1, `items` lists the folder's messages:

~~~
{::include ./examples/folder-split-part1.json}
~~~
{: #example-split-folder-part1 title="mail/Archive/folder.json in part 1"}

In part 2, which holds none of the folder's own messages, `items` is empty:

~~~
{::include ./examples/folder-split-part2.json}
~~~
{: #example-split-folder-part2 title="mail/Archive/folder.json in part 2"}

`mail/Archive/2024/folder.json` also appears in both parts.  The part 1 copy lists
messages m1 to m40000, and the part 2 copy lists messages m40001 to m80000.  An
importer merges both copies into the single folder "Archive/2024".

In an incremental export, both exported parts of the split "Archive" folder
would also carry the same complete 'removed' list of deleted items,
as would both parts of "Archive/2024".

# Changes
{:numbered="false"}

## Changes in draft-ietf-mailmaint-pdparchive-03
{:numbered="false"}

* Specified POSIX pax (tar) as the container format
* Allowed gzip or Zstandard compression of archive files
* Allowed exporters to split large folders across multiple archive files, and clarified
  how unique naming and UIDs and metadata files interact with that choice
* Added security considerations for the importer based on above choices

## Changes in draft-ietf-mailmaint-pdparchive-02
{:numbered="false"}

* Restructed the contact schema to allow direct use of base schema in cases where UID is not a required field
* Proposed how collection ID and folder nesting work together
* Proposed how references to other objects work generally
* Proposed how attachments and blobs work specifically
* Drafted Security Considerations including privacy

## Changes in draft-ietf-mailmaint-pdparchive-01
{:numbered="false"}

* Added JSON Schema (draft 2020-12) files for all defined data types: folder, archive, contact, address book, calendar, event, and task.
* Added a folder tombstone mechanism to support incremental exports that delete previously exported folders.
