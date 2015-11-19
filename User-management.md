#User management design

+ Exposes interface for user design.
 + Interface for user service:
    + CreateUser
    + UpdateUser
    + DeleteUser
    + DisableUser
    + GetUser
    + GetUsers - Can filter results based on 
      + Groups membership
      + Signed up for event.
  * Interface for User:
        + firstname: string
        + lastname: string
        + nickname: string
        + shortname: string
        + passstring: string
        + address: address
        + mail: string
        + phone: string
        + publicId: string
