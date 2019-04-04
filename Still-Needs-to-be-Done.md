All return contents should return a view instead.

Requirement Specifications
•	User shall consist of a username and a password they choose at account creation; these shall not be editable after creation. There shall also be fields for home address, email, and contact number that may be edited by user. There shall also be a binary field for driver status that is set to false and only changeable through administration and not readable by user.
•	The create request screen shall also have an optional "Upload File" button to attach screenshots of receipts from stores.
•	User must be able to search a list of their requests and edit any open request fields, once a request is accepted by driver the fields shall be un-editable. If change is desired the user shall have option to contact driver directly.
•	A driver shall extend from the user and shall have the binary field for driver status set to true. The driver shall have additional required information stored with their account, these will be a text field for the driver’s license, a separate text field for the make, model, year, and license plate number.
•	A user must be able to request driver status from administration by submission of driver’s license, Car year, make, model, and license plate.
•	Drivers shall have a link form their user page that allows them to see a list of open requests and select a delivery they are able to perform. Once accepted the delivery shall be assigned to that driver. A driver may only commit to one delivery at a time.
•	Once driver selects a delivery a generated email shall be sent to the requester with driver information (name, car information).
•	At completion of delivery a confirmation email will be sent to requesting user containing request number and date of completion.
Design Specification
•	Remove: Once a user enters the request page they should be required to submit their contact email and phone number.
•	For each request a user shall be able to optionally select a desired delivery time.
•	There shall be a page the driver can access via a login or personnel verification to view a list of open request within their area of delivery and accept a delivery. 
