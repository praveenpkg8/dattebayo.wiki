
```
type Address struct {
	DoorNo string `json:"door_no"`
	StreetName string `json:"street_name"`
	Area string `json:"area"`
	District string `json:"district"`
	State string `json:"state"`
	Country string `json:"country"`
	PinCode string `json:"pin_code"`
}
```

```
type PersonalDetails struct {
	Id string `json:"id,omitempty"`
	UserId string `json:"user_id"`
	Email string `json:"email"`
	PhoneNumber string `json:"phone_number"`
	AltPhoneNumber string `json:"alt_phone_number"`
	CurrentAddress Address `json:"current_address"`
	PermanentAddress Address `json:"permanent_address"`
}
``` 
```
type Brothers struct {
	Id string `json:"id,omitempty"`
	Name string `json:"name"`
	SudoName string `json:"sudo_name"`
	ReferredBy string `json:"referred_by"`
	ApprovalStatus string `json:"approval_status"`

}
```