```mermaid
classDiagram
direction BT
class ActivityLog {
   int locationId
   varchar(250) activityType
   varchar(1000) activityDescription
   datetime timeCreated
   int referenceId
   int id
}
class Attendance_KPI_PreviousSeason {
   int seasonId
   int active_Congregations
   int active_Participants
   int totalBeds
   int nov_attendance
   int dec_attendance
   int jan_attendance
   int feb_attendance
   int march_attendance
   int id
}
class ColdWeatherReportData {
   nvarchar(200) month
   int year
   datetime monthDate
   varchar(10) dayOfWeek
   int ghBeds
   int ghUtilization
   int congregationalBeds
   int congregationalBedsUtilization
   int totalBedsCapacityRITI
   int totalBedsUtilizedRITI
   int addedBeds
   int unUtilizedBeds
   varchar(500) notes
   bit isCold
   int overflowShelter
   int id
}
class ColdWeatherReportSettings {
   nvarchar(200) settingName
   int settingValue
   int id
}
class CongregationLog {
   int locationId
   datetime actionDate
   int actionBy
   varchar(50) action
   varchar(500) actionFields
   varchar(250) userName
   int id
}
class Coordinator {
   int humanId
   int locationId
   bit isPrimary
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class Frequency {
   int locationId
   int frequencyTypeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class FrequencyType {
   varchar(30) frequencyType
   datetime timeCreated
   datetime timeRetired
   int id
}
class Gender {
   nvarchar(50) genderAccepted
   int id
}
class HostLocationType {
   varchar(30) HostLocationType
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMore {
   nvarchar(30) HostMoreOption
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMoreLocation {
   int locationId
   int seasonId
   int hostMoreId
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class Location {
   int congregationId
   bit hostLocal
   varchar(100) locationName
   nvarchar(70) addressLine1
   nvarchar(70) addressLine2
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationNotes {
   int locationId
   varchar(1000) note
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationRegistrationDetails {
   int locationId
   int seasonId
   int genderId
   int transportTypeId
   int transportCapacity
   int frequencyTypeId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(3000) scheduleDaysOfTheYear
   varchar(80) congregationStreet
   varchar(80) congregationStreet2
   varchar(80) congregationCity
   varchar(80) congregationState
   int congregationZip
   varchar(80) congregationPhone
   int congregationProviderId
   varchar(80) hostLocationStreet
   varchar(80) hostLocationStreet2
   varchar(80) hostLocationCity
   varchar(80) hostLocationState
   int hostLocationZip
   bit hostLocal
   int primaryCoordHumanId
   varchar(5000) primaryCoordNotes
   varchar(40) primaryCoordPrefCommunication
   int secondaryCoordHumanId
   varchar(5000) secondaryCoordNotes
   varchar(40) secondaryCoordPrefCommunication
   varchar(3000) hostMoreIds
   varchar(10) pickupTime
   int id
}
class LocationSeasonal {
   int locationId
   int seasonId
   int genderId
   int transportId
   int frequencyId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   datetime timeRetired
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(10) pickupTime
   datetime BedsCapacityVsAllotmentEmail
   datetime IncompleteRegistrationEmail
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Priority {
   nvarchar(50) priority
   int id
}
class Program {
   int ctid
   varchar(50) programName
   varchar(3000) programDescription
   bit autoEnroll
   datetime timeCreated
   datetime timeRetired
   bit isResidential
   bit allowUnder18
   int id
}
class Provider {
   varchar(500) locationDescription
   varchar(80) providerName
   varchar(500) website
   varchar(80) street
   varchar(80) street2
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(80) contactName
   varchar(80) contactPhone
   varchar(80) contactEmail
   datetime timeCreated
   datetime timeRetired
   int providerTypeId
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Schedule {
   int locationId
   int seasonId
   int genderId
   int totalBeds
   int reservedBeds
   int dayOfYear
   varchar(3000) notes
   datetime timeCreated
   datetime timeUpdated
   datetime timeCancelled
   datetime timeRetired
   varchar(50) HostLocationType
   int id
}
class ScheduleParticipant {
   int participantId
   int scheduleId
   int locationId
   int seasonId
   int dayOfYear
   datetime timeCreated
   datetime timeRetired
   int id
}
class Seasons {
   nvarchar(50) Seasons
   int id
}
class Settings {
   nvarchar(50) settingName
   nvarchar(max) settingValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class ShelterTickets {
   date datePrinted
   int regularTickets
   int plusTickets
   int doublePlusTickets
   int ifRoomTickets
   datetime timeCreated
   datetime timeRetired
   int id
}
class Status {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class Support {
   nvarchar(50) title
   int locationId
   int ticketTypeId
   datetime dueDate
   datetime completedDate
   int statusId
   nvarchar(100) congregationNotes
   nvarchar(100) RITINotes
   int staffId
   int priority
   nvarchar(100) Contact
   datetime timeCreated
   datetime timeRetired
   int id
}
class SupportStatus {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class Tasks {
   int locationId
   int taskTypeId
   nvarchar(50) title
   datetime dueDate
   int staffId
   int priority
   int statusId
   nvarchar(max) notes
   datetime timeCreated
   datetime timeRetired
   nvarchar(255) contact
   datetime completedDate
   int assignerId
   int participantId
   int id
}
class TotalBedsPerCongregation {
   varchar(100) locationName
   int seasonId
   int totalBeds
   int id
}
class Transport {
   int locationId
   int transportTypeId
   int capacity
   datetime timeCreated
   datetime timeRetired
   int id
}
class TransportType {
   varchar(100) transportType
   datetime timeCreated
   datetime timeRetired
   int id
}
class WaitList {
   int participantid
   int WaitListProgramId
   text details
   datetime dateadded
   datetime dateremoved
   int id
}
class WaitListPrograms {
   int programId
   datetime timeCreated
   datetime timeRetired
   int providerId
   int id
}
class WaitListSnapshot {
   int totalPeopleOnWaitlist
   date snapshotDate
   int id
}
class WaitListView {
   int waitlist_id
   int waitlist_program_id
   varchar(50) program_name
   datetime date_added
   int participant_id
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   date BirthDate
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   text Notes
}
class taskType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}
class ticketType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}

Coordinator  -->  Human : humanId:id
Coordinator  -->  Location : locationId:id
Frequency  -->  FrequencyType : frequencyTypeId:id
Frequency  -->  Location : locationId:id
HostMoreLocation  -->  HostMore : hostMoreId:id
HostMoreLocation  -->  Location : locationId:id
HostMoreLocation  -->  Seasons : seasonId:id
LocationNotes  -->  Location : locationId:id
LocationSeasonal  -->  Frequency : frequencyId:id
LocationSeasonal  -->  Gender : genderId:id
LocationSeasonal  -->  HostLocationType : hostLocationTypeId:id
LocationSeasonal  -->  Location : locationId:id
LocationSeasonal  -->  Seasons : seasonId:id
LocationSeasonal  -->  Transport : transportId:id
Provider  -->  ProviderType : providerTypeId:id
Schedule  -->  Gender : genderId:id
Schedule  -->  Location : locationId:id
Schedule  -->  Schedule : id
Schedule  -->  Seasons : seasonId:id
ScheduleParticipant  -->  Location : locationId:id
ScheduleParticipant  -->  Participant : participantId:id
ScheduleParticipant  -->  Schedule : scheduleId:id
ScheduleParticipant  -->  Seasons : seasonId:id
Support  -->  Human : staffId:id
Support  -->  Location : locationId:id
Support  -->  Priority : priority:id
Support  -->  SupportStatus : statusId:id
Support  -->  ticketType : ticketTypeId:id
Tasks  -->  Human : staffId:id
Tasks  -->  Location : locationId:id
Tasks  -->  Priority : priority:id
Tasks  -->  Status : statusId:id
Tasks  -->  taskType : taskTypeId:id
Transport  -->  Location : locationId:id
Transport  -->  TransportType : transportTypeId:id
WaitList  -->  Participant : participantid:id
WaitList  -->  WaitListPrograms : WaitListProgramId:id
WaitListPrograms  -->  Program : programId:id
WaitListPrograms  -->  Provider : providerId:id

```