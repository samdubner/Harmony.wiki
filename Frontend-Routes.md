# Frontend Routes and Components
+ `/signup` - signup page
    + SessionForm
+ `/login` - login page
    + SessionForm
+ `/home` - home page
    + ServerIndex
        + ServerIndexItem
    + GroupIndex
        + GroupIndexItem
    + UserIndex
        + UserIndexItem
+ `/servers/:serverId` - when viewing any channel in a server
    + ServerIndex
        + ServerIndexItem
    + ChannelIndex
        + ChannelIndexItem
    + MessageIndex
        + MessageIndexItem
    + UserIndex
        + UserIndexItem
+ `/groups/:groupId` - when viewing any group
    + ServerIndex
        + ServerIndexItem
    + GroupIndex
        + GroupIndexItem
    + MessageIndex
        + MessageIndexItem
    + UserIndex
        + UserIndexItem