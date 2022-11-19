Brotherhood Discussion:
- New subdomain app on click of a button
- Interactive forms
	- Explain how your data is in safe form
	- 5 steps form has to be there
	- Account creation process
- Data layer has been attached below. 
- New session
- what is the brotherhood
- only the core team can see this 
- Interactive forms
	- how your data is safe
	- subdomain
		svk's.brotherhood.schumy
- ID card [Single step vs Next Step]
	- ID card Name sudo
	- phone number
	- current location
	- current address[currently resides]
	- Permanent address[home town]
	- personal details
	- country
	- City
	- pin code
	- contact detail
	- OTP[]
	- Alt contact details
	- emergency contact
second page[original proof]
- place supported address proof

- Id card data 
	- sudo DP and sudo name
	- Name uniqueness

- Referral codes
	- starting verification
	- referral code tracking
	- Excel sheet [phase 1] or dashboard [phase 2]

- Authentication authorization process
- Save as a draft with temp credentials


Form filling steps
-----
1. General Account information(id, name email, referral code/link) [email verification and referral verification]
2. contact details (phone number, Alt phone number) - verification
3. Address details (current, permanent)
4. Proof upload section (current, permanent)
5. Generate id card/mail, id card afterwards

Services:
----
1. User creation
2. Referral management
3. Verification
   - OTP verification
   - email verification
   - docs verification
   - ID card verification 
4. Document management
5. ID card generation

User Journey
----
1. The user would click a button right-hand corner of the landing page. On clicking, it would redirect him to the subdomain of brotherhood
2. Request for name email and referral code and email and referral code verification would be managed here.
3. Contact details + phn verification
4. Document upload section 
5. Generate an id card, where your name would be asked for plus uniqueness has to be enforced (but should be handled in a better way)

Data Modelling
-----
Account
- id
- name
- sudo name
- gender
- DoB
- email
- phone number
- Alt phone number
- Alt contact details / emergency number
	- name
	- phone number
	- relationship
- current address
	- door no
	- street name
	- area/locality
	- District
	- state/province
	- country
- Permanent address
	- door no
	- street name
	- area/locality
	- District
	- state/province
	- country
- current proof
- permanent proof
- Referral link
	- referred by # accoun_id
	- name # account name

Verification
- email
- OTP

Country wise selection

Post Data validation
cluster formation

- Europe data

What is next after the id carder 

Discussion:
----
Verify email notification - continuous polling or socket opening 


API Convention
---
- POST /api/v1/brothers
- PATCH /api/v1/brothers
- POST /api/v1/documents
- POST /api/v1/brothers/username
- POST /api/v1/verify/referal-code
- POST /api/v1/verify/email
- POST /api/v1/verify/phone