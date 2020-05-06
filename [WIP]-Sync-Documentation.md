# Sangat Sync & Bani Controller

Sangat Sync and Bani controller are ways with which Sttm Desktop and Sttm Web can control each other. This is done through a special Sangat Sync API that can be used by any other app to be controlled by or control the desktop software. 

Sync API URL : https://api.sikhitothemax.org
Socket Source: `${SYNC_API_URL}/socket.io/socket.io.js`

## Initiate Sync
Path: ``${SYNC_API_URL}/sync/begin/${host}`
Where `host` is user Id.

## End Sync
Path: `${SYNC_API_URL}/sync/end/${namespaceString}`

## The `data` Event
There is only one event that we listen to or emit. This event is called `data`. Refer SikhiToTheMax API for more details on that. For this documentation, all we need to know is that all our socket `emit`s and `on`s will be using the event name as 'data'. Type and host is what differentiate these events when coming from multiple devices or when they are intended for different purposes.

## Send Request with Pin
Web or any other host send a `request-control`. The format for that is
```javascript
{
   host: 'sttm-web' | 'sunder-gutka' | more...?
   type: 'request-control'
   pin: 1234 
}
```

## Receive Acknowledgement from desktop if pin is correct
```javascript
{
   host: 'sttm-desktop'
   type: 'response-control'
   success: true | false 
}
```

## Receive a shabad from desktop
When you receive a shabad from desktop, following will be the format of the data received that you can use with BaniDB API to fetch required data.
```javascript
{
   type: 'shabad',
   host: 'sttm-desktop',
   id: currentShabad.id,
   shabadid: currentShabad.id, // @deprecated
   highlight: highlightId,
   homeId: homeId,
}
```

