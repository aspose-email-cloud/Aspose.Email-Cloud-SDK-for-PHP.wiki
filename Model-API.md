There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([createCalendar](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#CreateCalendar)):

```php
$startDate = $startDate == null ? new DateTime() : $startDate;
$endDate = $startDate->add(new DateInterval("PT1H"));
$fileName = uniqid() . ".ics";
$api->createCalendar(new CreateCalendarRequest(
    $fileName,
    new HierarchicalObjectRequest(
        new HierarchicalObject("CALENDAR", null, array(
            new PrimitiveObject("LOCATION", null, "location"),
            new PrimitiveObject("STARTDATE", null, $startDate->format(DateTime::ATOM)),
            new PrimitiveObject("ENDDATE", null, $endDate->format(DateTime::ATOM)),
            new HierarchicalObject("ORGANIZER", null, array(
                new PrimitiveObject("ADDRESS", null, "organizer@am.ru"),
                new PrimitiveObject("DISPLAYNAME", null, "Organizer Man"))),
            new HierarchicalObject("ATTENDEES", null, array(
                new IndexedHierarchicalObject("ATTENDEE", null, 0, array(
                    new PrimitiveObject("ADDRESS", null, "attendee@am.ru"),
                    new PrimitiveObject("DISPLAYNAME", null, "Attendee Man"))))))),
        new StorageFolderLocation(self::$storage, self::$folder))));
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([getCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetCalendarModel))
- Save CalendarDto to file on Storage ([saveCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#SaveCalendarModel))
- Get list of iCalendar files from Storage folder ([getCalendarModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetCalendarModelList))
- Get iCalendar file from Storage as AlternateView ([getCalendarModelAsAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetCalendarModelAsAlternate))
- Convert CalendarDto to AlternateView ([convertCalendarModelToAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#ConvertCalendarModelToAlternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/CalendarDto.md) object:

```php
$calendar = (new CalendarDto())
    ->setAttendees(array(new MailAddress("Attendee Name", "attendee@aspose.com", "Accepted")))
    ->setDescription("Some description")
    ->setSummary("Some summary")
    ->setOrganizer(new MailAddress("Organizer Name", "organizer@aspose.com", "Accepted"))
    ->setStartDate(new DateTime())
    ->setEndDate((new DateTime())->add(new DateInterval("PT1H")))
    ->setLocation("Some location");
```
This model could be saved as an .ics file:
```php
$folderLocation = new StorageFolderLocation($storage, $folder);
$calendarFile = uniqid() . ".ics";
$api->saveCalendarModel(
    new SaveCalendarModelRequest(
        $calendarFile,
        new StorageModelRqOfCalendarDto($calendar, $folderLocation)));
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/AlternateView.md):
```php
$alternate = $api->convertCalendarModelToAlternate(
    new ConvertCalendarModelToAlternateRequest(
        new CalendarDtoAlternateRq($calendar, "Create")));
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([getEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetEmailModel))
- Save EmailDto to file on storage, using one of supported formats ([saveEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#SaveEmailModel))
- Get list of email documents from Storage folder ([getEmailModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetEmailModelList))
- Send email using built-in client ([sendEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#SendEmailModel))
- Add an email to specified folder in email account ([appendEmailModelMessage](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AppendEmailModelMessage))
- Fetch message from email account ([fetchEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#FetchEmailModel))
- Get messages from email account folder ([listEmailModels](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#ListEmailModels))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/AlternateView.md) from previous example:
```php
$email = (new EmailDto())
    ->setAlternateViews(array($alternate))
    ->setFrom(new MailAddress("Organizer Name", "organizer@aspose.com"))
    ->setTo(array(new MailAddress("Attendee Name", "attendee@aspose.com")))
    ->setSubject("Some subject")
    ->setBody("Some body");
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```php
$emailFile = uniqid() . ".eml";
$api->saveEmailModel(
    new SaveEmailModelRequest(
        "Eml", $emailFile,
        new StorageModelRqOfEmailDto($email, $folderLocation)));
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```php
//First, if there is no email client account configuration on storage:
//Create an IMAP account
$imapFile = uniqid() . ".account";
$api->saveMailAccount(
    new SaveMailAccountRequest(
        new SaveEmailAccountRequest(
            "imap.aspose.com", 993, "organizer@aspose.com", "Auto", "IMAP", "IMAP account",
            new StorageFileLocation($storage, $folder, $imapFile),
            "OrganizerPassword")));
//Create a SMTP account
$smtpFile = uniqid() . ".account";
$api->saveMailAccount(
    new SaveMailAccountRequest(
        new SaveEmailAccountRequest(
            "smtp.aspose.com", 465, "organizer@aspose.com", "Auto", "SMTP", "SMTP account",
            new StorageFileLocation(self::$storage, self::$folder, $smtpFile),
            "OrganizerPassword")));

//Then, send the email
$api->sendEmailModel(
    new SendEmailModelRequest(
        new SendEmailModelRq(
            $imapFile, $smtpFile,
            $folderLocation, $email)));
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md) ([getContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetContactModel))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md) to Storage ([saveContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#SaveContactModel))
- Get list of VCard files from Storage folder ([getContactModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#GetContactModelList))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md) ([aiBcrParseModel](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiBcrParseModel))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md):
```php
$contact = (new ContactDto())
    ->setGender("Male")
    ->setSurname("Thomas")
    ->setGivenName("Alex")
    ->setEmailAddresses(array(new EmailAddress(
        new EnumWithCustomOfEmailAddressCategory("Work"),
        "Alex Thomas", true, null, "alex.thomas@work.com")))
    ->setPhoneNumbers(array(new PhoneNumber(
        new EnumWithCustomOfPhoneNumberCategory("Work"),
        "+49211424721", true)));
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `Value` and `Description`. `Description` field is used only if `Value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```php
$number->setCategory(new EnumWithCustomOfPhoneNumberCategory("Custom", "For friends"));
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md) to the storage:

```php
        $contactFile = uniqid() . ".vcf";
        $api->saveContactModel(
            new SaveContactModelRequest(
                "VCard", $contactFile,
                new StorageModelRqOfContactDto(
                    $contact,
                    new StorageFolderLocation($storage, $folder))));
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/ContactDto.md):
```php
$content = file_get_contents($imageFilePath);
$imageBase64 = base64_encode($content);
$result = $api->aiBcrParseModel(new AiBcrParseModelRequest(
    new AiBcrBase64Rq(null, array(new AiBcrBase64Image(true, $imageBase64)))));
$firstVCard = $result->getValue()[0];
echo $firstVCard->getDisplayName();
```