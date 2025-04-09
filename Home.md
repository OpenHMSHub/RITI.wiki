```mermaid
classDiagram
direction BT
    class ActivityLog {
	    int locationId
	    datetime timeCreated
	    int referenceId
	    int id
	    varchar(250) activityType
	    varchar(1000) activityDescription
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
	    int year
	    datetime monthDate
	    int ghBeds
	    int ghUtilization
	    int congregationalBeds
	    int congregationalBedsUtilization
	    int totalBedsCapacityRITI
	    int totalBedsUtilizedRITI
	    int addedBeds
	    int unUtilizedBeds
	    bit isCold
	    int overflowShelter
	    int id
	    nvarchar(200) month
	    varchar(10) dayOfWeek
	    varchar(500) notes
    }

    class ColdWeatherReportSettings {
	    int settingValue
	    int id
	    nvarchar(200) settingName
    }

    class CongregationLog {
	    int locationId
	    datetime actionDate
	    int actionBy
	    int id
	    varchar(50) action
	    varchar(500) actionFields
	    varchar(250) userName
    }

    class Coordinator {
	    int humanId
	    int locationId
	    bit isPrimary
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(5000) notes
    }

    class Frequency {
	    int locationId
	    int frequencyTypeId
	    datetime timeCreated
	    datetime timeRetired
	    int id
    }

    class FrequencyType {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(30) frequencyType
    }

    class Gender {
	    int id
	    nvarchar(50) genderAccepted
    }

    class HostLocationType {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(30) HostLocationType
    }

    class HostMore {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(30) HostMoreOption
    }

    class HostMoreLocation {
	    int locationId
	    int seasonId
	    int hostMoreId
	    int id
    }

    class Human {
	    date dob
	    int familyId
	    datetime timeCreated
	    date timeDeceased
	    date timeRetired
	    int zipCode
	    int pictureId
	    int CTID
	    smallint dobQuality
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
	    bit mentalHealth
	    bit chronicHealthCoditions
	    bit physicalDisability
	    bit developmentalDisability
	    bit substanceAbuse
	    date lastHmisUpdateDate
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
	    varchar(50) firstName
	    varchar(50) middleName
	    varchar(50) lastName
	    varchar(50) nickname
	    varchar(30) suffix
	    varchar(30) phone
	    varchar(60) email
	    varchar(50) emergencyContactName
	    varchar(30) emergencyContactPhone
	    varchar(60) emergencyContactEmail
	    varchar(70) street
	    varchar(40) city
	    varchar(40) state
	    varchar(40) altPhone
	    varchar(40) preferredCommunication
	    char(9) SSN
	    varchar(200) employer
	    varchar(200) school
	    varchar(25) breezeId
	    varchar(3000) notes
	    varchar(50) employment_type
	    varchar(50) substanceAbuseType
	    varchar(100) lastHmisUpdateBy
    }

    class Location {
	    int congregationId
	    bit hostLocal
	    int zipCode
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(100) locationName
	    nvarchar(70) addressLine1
	    nvarchar(70) addressLine2
	    varchar(30) city
	    varchar(20) state
    }

    class LocationNotes {
	    int locationId
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(1000) note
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
	    datetime timeCreated
	    int bedsProjected
	    int bedsActual
	    int dateSelectionPattern
	    int congregationZip
	    int congregationProviderId
	    int hostLocationZip
	    bit hostLocal
	    int primaryCoordHumanId
	    int secondaryCoordHumanId
	    int id
	    varchar(100) otherServiceList
	    varchar(3000) serviceNotes
	    varchar(3000) notes
	    varchar(300) partners
	    varchar(3000) scheduleComments
	    varchar(100) otherHostMore
	    varchar(20) dateSelectionDays
	    varchar(3000) scheduleDaysOfTheYear
	    varchar(80) congregationStreet
	    varchar(80) congregationStreet2
	    varchar(80) congregationCity
	    varchar(80) congregationState
	    varchar(80) congregationPhone
	    varchar(80) hostLocationStreet
	    varchar(80) hostLocationStreet2
	    varchar(80) hostLocationCity
	    varchar(80) hostLocationState
	    varchar(5000) primaryCoordNotes
	    varchar(40) primaryCoordPrefCommunication
	    varchar(5000) secondaryCoordNotes
	    varchar(40) secondaryCoordPrefCommunication
	    varchar(3000) hostMoreIds
	    varchar(10) pickupTime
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
	    datetime timeCreated
	    datetime timeRetired
	    int bedsProjected
	    int bedsActual
	    int dateSelectionPattern
	    datetime BedsCapacityVsAllotmentEmail
	    datetime IncompleteRegistrationEmail
	    int id
	    varchar(100) otherServiceList
	    varchar(3000) serviceNotes
	    varchar(3000) notes
	    varchar(300) partners
	    varchar(3000) scheduleComments
	    varchar(100) otherHostMore
	    varchar(20) dateSelectionDays
	    varchar(10) pickupTime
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
	    int id
	    nvarchar(50) priority
    }

    class Program {
	    int ctid
	    bit autoEnroll
	    datetime timeCreated
	    datetime timeRetired
	    bit isResidential
	    bit allowUnder18
	    int id
	    varchar(50) programName
	    varchar(3000) programDescription
    }

    class Provider {
	    int zipCode
	    datetime timeCreated
	    datetime timeRetired
	    int providerTypeId
	    int id
	    varchar(500) locationDescription
	    varchar(80) providerName
	    varchar(500) website
	    varchar(80) street
	    varchar(80) street2
	    varchar(80) city
	    varchar(80) state
	    varchar(80) phone
	    varchar(80) email
	    varchar(80) contactName
	    varchar(80) contactPhone
	    varchar(80) contactEmail
    }

    class ProviderType {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(200) providerTypeName
	    varchar(500) providerTypeDescription
    }

    class Schedule {
	    int locationId
	    int seasonId
	    int genderId
	    int totalBeds
	    int reservedBeds
	    int dayOfYear
	    datetime timeCreated
	    datetime timeUpdated
	    datetime timeCancelled
	    datetime timeRetired
	    int id
	    varchar(3000) notes
	    varchar(50) HostLocationType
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
	    int id
	    nvarchar(50) Seasons
    }

    class Settings {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) settingName
	    nvarchar(max) settingValue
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
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) Status
    }

    class Support {
	    int locationId
	    int ticketTypeId
	    datetime dueDate
	    datetime completedDate
	    int statusId
	    int staffId
	    int priority
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) title
	    nvarchar(100) congregationNotes
	    nvarchar(100) RITINotes
	    nvarchar(100) Contact
    }

    class SupportStatus {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) Status
    }

    class Tasks {
	    int locationId
	    int taskTypeId
	    datetime dueDate
	    int staffId
	    int priority
	    int statusId
	    datetime timeCreated
	    datetime timeRetired
	    datetime completedDate
	    int assignerId
	    int participantId
	    int id
	    nvarchar(50) title
	    nvarchar(max) notes
	    nvarchar(255) contact
    }

    class TotalBedsPerCongregation {
	    int seasonId
	    int totalBeds
	    int id
	    varchar(100) locationName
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
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    varchar(100) transportType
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
	    datetime date_added
	    int participant_id
	    date BirthDate
	    int RaceId
	    int GenderId
	    text Notes
	    varchar(50) program_name
	    varchar(50) FirstName
	    varchar(50) MiddleName
	    varchar(50) LastName
	    varchar(60) Race
	    varchar(50) Gender
    }

    class taskType {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) type
    }

    class ticketType {
	    datetime timeCreated
	    datetime timeRetired
	    int id
	    nvarchar(50) type
    }

    class UntitledClass {
    }

    Coordinator --> Human : humanId
    Coordinator --> Location : locationId
    Frequency --> FrequencyType : frequencyTypeId
    Frequency --> Location : locationId
    HostMoreLocation --> HostMore : hostMoreId
    HostMoreLocation --> Location : locationId
    HostMoreLocation --> Seasons : seasonId
    LocationNotes --> Location : locationId
    LocationSeasonal --> Frequency : frequencyId
    LocationSeasonal --> Gender : genderId
    LocationSeasonal --> HostLocationType : hostLocationTypeId
    LocationSeasonal --> Location : locationId
    LocationSeasonal --> Seasons : seasonId
    LocationSeasonal --> Transport : transportId
    Provider --> ProviderType : providerTypeId
    Schedule --> Gender : genderId
    Schedule --> Location : locationId
    Schedule --> Schedule : id
    Schedule --> Seasons : seasonId
    ScheduleParticipant --> Location : locationId
    ScheduleParticipant --> Participant : participantId
    ScheduleParticipant --> Schedule : scheduleId
    ScheduleParticipant --> Seasons : seasonId
    Support --> Human : staffId
    Support --> Location : locationId
    Support --> Priority : priority
    Support --> SupportStatus : statusId
    Support --> ticketType : ticketTypeId
    Tasks --> Human : staffId
    Tasks --> Location : locationId
    Tasks --> Priority : priority
    Tasks --> Status : statusId
    Tasks --> taskType : taskTypeId
    Transport --> Location : locationId
    Transport --> TransportType : transportTypeId
    WaitList --> Participant : participantid
    WaitList --> WaitListPrograms : WaitListProgramId
    WaitListPrograms --> Program : programId
    WaitListPrograms --> Provider : providerId
    Location -- UntitledClass


```