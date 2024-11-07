Generic Page Object Model (GPOM)


1. Introduction
The generic page model tries to abstract the common look and behavior on a webpage and standardize the testing activities. The test case is defined as a test flow to go through page by page. Within each page, it will focus on any activity within the page only. Test flow controls logic between pages.
2. Objectives
To improve the maintainability and readability of test scripts.
To promote code reuse and reduce duplication across tests.
Support multi-customer testing 


3. GPOM Overview
The GPOM structure is based on creating page definitions for each page of the application. Each test case follows a corresponding test flow.
3.1 Test Flows structure
Common
BookingBaseTestFlow
UiBookingBaseTestFlow
UiBookingBaseNonVirtualTestFlow
UiBookingBaseVirtualTestFlow
ApiBookingBaseTestFlow
ApiBookingBaseNonVirtualTestFlow
ApiBookingBaseVirtualTestFlow
API
ApiDirectTestFlow
ApiRetailTestFlow
ApiPhoneTestFlow
ApiVirtualTestFlow
UI
UiDirectTestFlow
UiRetailTestFlow
UiPhoneTestFlow
UiVirtualTestFlow

3.2 Page definition types
Static Field: element displayed with pre-defined content
Dynamic Field: element displayed with dynamically generated content
Input Field: input field that can be “typed” or “clicked”
Clickable Field: button/link
Page definition example
Constant file:
import { PageDef } from '../page_constants';
import { FieldType } from '../../common/field_types';


export const AppointmentCancellationPageKey = {
   cancelThisButton: 'CANCEL THIS',
   keepAppointmentButton: 'KEEP APPOINTMENT',
   cancellationReason: 'Cancellation Reason',
};


export const CancellationReasonOptions = {
   appointmentConflict: 'Appointment conflict',
   workConflict: 'Work conflict',
   tooSickToAttend: 'Too sick to attend',
   outOfTown: 'Out of town',
   feelingBetter: 'Feeling better',
   personalReasons: 'Personal reasons',
};


export const AppointmentCancellationPageDef: PageDef = {
   staticFields: {
       title: {
           fieldSelector: 'div[class^=schedulingFlow] h1[class^=title]',
           expectedValue: 'Why do you want to cancel?',
       },
   },


   dynamicFields: {},


   inputFields: {
       [AppointmentCancellationPageKey.cancellationReason]: {
           orderNo: 1,
           fieldType: FieldType.radio,
           fieldSelector: {
               [CancellationReasonOptions.appointmentConflict]:
                   '[role=radiogroup] label:nth-child(1) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
               [CancellationReasonOptions.workConflict]:
                   '[role=radiogroup] label:nth-child(2) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
               [CancellationReasonOptions.tooSickToAttend]:
                   '[role=radiogroup] label:nth-child(3) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
               [CancellationReasonOptions.outOfTown]:
                   '[role=radiogroup] label:nth-child(4) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
               [CancellationReasonOptions.feelingBetter]:
                   '[role=radiogroup] label:nth-child(5) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
               [CancellationReasonOptions.personalReasons]:
                   '[role=radiogroup] label:nth-child(6) span[data-e2e-tag="default_page_Cancellation Reason_Radio_Button"]',
           },
       },
   },


   clickableFields: {
       [AppointmentCancellationPageKey.cancelThisButton]: {
           fieldSelector:
               'button[data-e2e-tag="cancellationReason_ContinueButton"]',
       },
       [AppointmentCancellationPageKey.keepAppointmentButton]: {
           fieldSelector:
               'button[data-e2e-tag="cancellationReason_PreviousButton"]',
       },
   },
};




Page:
import BasePage from '../base/base_page';
import { Page }from 'playwright';
import * as PageConstants from '../../constants/intsched/appointment_cancellation_constants';


export default class AppointmentCancellationPage extends BasePage {
   constructor(page: Page) {
       super(page);
       this.initPageDef(PageConstants, 'AppointmentCancellationPageDef');
   }
}

initPageDef() gets a constant file and initializes it

4. Advantages of GPOM
Handle “activities” on a web element through a single entry utility makes it possible to adjust the handling of those elements easily
It is easy for people to team up on building test cases.
Step 1: Define pageKey
Step 2: Define pageDef
Less dependencies on the testing tool Playwright. The migration to different testing tools will be seamless by replacing the pageUtils


5. Implementation Guidelines
Create a Page Definition for each page: Each distinct page in the application should have a corresponding page definition.
Use descriptive names: Classes and methods should be named to reflect their purpose, enhancing code clarity.
Create a Test Flow for each flow type: Collect all flows with similar actions in the base test flow and separate differences in each test flow
Keep tests simple
6. Test Case Example
test('Direct - ExistingPatient - Self - demographics(keep demo) - payment(insurance as primary - Required) - happyValidation @C43718', async ({
       page,
   }) => {
       const testCaseConfig: TestCaseConfig = {
           product: ProductTypeDefinitions.direct,
           featureToggles: {
               custom_existing_user: true,
           } as unknown as FeatureToggles,
           groups: [],
           priority: TestPriorityDefinitions.p2,
           testTypes: [TestTypeDefinitions.integrationUi],
           brand: config.customerSpecific.brand,
       };
       const result = await ConfigUtils.shouldRun(testCaseConfig);
       test.skip(!result.shouldRun, result.reason);
       const testFlowInfo =
           await TestDataUtils.getDirectSchedulingUrlAndInfo();
       const testFlow = new UiDirectTestFlow(page, testFlowInfo);
       const patientData = await TestDataGenerator.getExistingPatientData(
           testFlowInfo,
       );
       const reason =
           'ExistingPatient - Self - insurance as primary - happyValidation';
       const patientData2 = TestDataGenerator.getNewPatientData(testFlowInfo);
       const reason2 = `Updated ${reason}`;
       await testFlow.bookingExistingPatientSelf(StatusCode.happyValidation, {
           credential: patientData.credential,
           demographicsInfo: patientData.demographicsData,
           paymentType: NonVirtualPaymentType.insurance,
           paymentInfo: {
               isPrimary: true,
               insuranceInfo: TestDataGenerator.getInsuranceDataRequired(),
           },
           visitReason: reason,
           updatedDemographicsInfo: patientData2.demographicsData,
           updatedPaymentType: NonVirtualPaymentType.insurance,
           updatedPaymentInfo: {
               isPrimary: true,
               insuranceInfo: TestDataGenerator.getInsuranceDataRequired(),
           },
           updatedVisitReason: reason2,
       });
   });

Each test case has a title and test case ID.
The testCaseConfig is used for test run control. It has the following properties:
product: string; // provide for which product type the test case should run 
features: FeatureToggles | undefined; // is an object that contains boolean flags controlling various features for the test case.
groups: string[]; // if no group is specified here, the test case should run for all groups
priority: string; // test case priority p0, p1, p2
testTypes: string // which test type belongs to the test case
brand: string // specifies brand


testFlowInfo
In testFlowInfo generates needed data for URL collection and future usage(e.g. emrSystem, URL which will launch, min/max age, departmentId, etc.) 

testFlow
After collecting testFlowInfo create an object of testFlow

patientData
Gets existing patient data (for new users generates patient data):
     Patient data gets from:
SimEmr - if in run command added ‘PREFER_SIMEMR=true’ the information received from SimEmr is used
API - gets using getPatientDataFromForqPatient() function passing to it patientGuid 
Config file - from config file, if not able to get data from API            

reason
provides a reason for the appointment creation

testFlow.bookingExistingPatientSelf()
bookingExistingPatientSelf function gets StatusCode and Data object and books an appointment. The test flow file provides steps for appointment creation. Here are the steps:
_timeslotAndCovid
_selectiveDemographics
_commonLoginSignIn
_closeTimeslotPopup
_demographics
_visitReason
_payment
_visitSummary
 bookAppointment
_postBookingNonVirtualBasicValidation
_postBookingExtraValidation
_cancelAppointment
_postAppointmentCleanUp
7. Conclusion
The Generic Page Object Model (GPOM) benefits test automation by abstracting common elements, standardizing test flows, and simplifying test design. GPOM enhances test maintainability through a structured approach, reduces tool dependency, and enables easy collaboration. By focusing on page-specific activities and managing transitions through well-defined test flows, GPOM improves the clarity and robustness of test cases.

