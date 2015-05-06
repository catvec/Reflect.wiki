#Todo
- [ ] Implement storage of XMPP credentials
 - [ ] Create `XMPPIdentity` model
 - [ ] Create adapter to store identity with [`AccountManager.addAccountExplicitly(String username, String password, Bundle userData)`](http://developer.android.com/reference/android/accounts/AccountManager.html#addAccountExplicitly(android.accounts.Account, java.lang.String, android.os.Bundle))
- [ ] Implement User settings using `PreferenceManager.getDefaultSharedPreferences(context).edit(key, value)`
- [ ] Implement XMPPMessagingProvider
 - [ ] `XMPPMessagingProvider.fetchMessage()`
 - [ ] `XMPPMessagingProvider.fetchContact()`
 - [ ] `XMPPMessagingProvider.fetchConversation()`
