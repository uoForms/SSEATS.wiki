# Projects, Actors and Use Cases - CWS (also known as POMME)

Here are the main actors and use cases for the CWS system from the point of view of uOttawa projects specifics to the CWS software system.

The CWS software system supports a many different applications for collaborative functional scoring.

Each application is specific to a particular clinical organization and has its own specific database. However the user interface and database schema is the same for all applications.

## Projects:

-Mobile Web CWS (Current) - Group Assessment

-React Native CWS (X)

-Secure Hosted CWS

-Export and Analytics CWS (X)

-Individual Provider Patient Assessment CWS (multi-select)

-Application Deployment and Configuration CWS Portal (Minimal as necessary)

-Time-Based Assessment Tracking and Reporting CWS (Group and Individual)

-Audit Trail Service (not specific to CWS)

## Actors

### Actor: Care Coordinator (could be Lead Provider or admin acting on behalf of Lead Provider or consultant guiding Lead Provider)
-Manage group assessments

-Create a Group Patient Assessment for a specific patient and defines team of care providers for that patient 

-Schedule a case conference meeting

-Facilitate a case conference meeting (in person or virtual)

-Display and prepare reports to review the function scoring for a patient

-Fill in the conclusions, action plan for a group assessment

-Finalize (sign) the Group Patient Assessment

-Create Product(?)

### Actor: Provider

-Creates individual assessment of Patient (multi-select)

-Publishes signed assessments to a group assessment 

-Can add/remove/modify own scores during group assessment

-Can view group assessment at any time including uploading/input scores of others

-Can view time-based tracking and reports for both group and individual assessments


### Actor: Patient

-Uploads individual self-assessment

-Can view signed group assessment

### Actor: Administrator

-Secure Hosting: Databases, Users and Security controls

-Exports and analytics

-Application creating, configuration and deployment

-View Audit Trail
