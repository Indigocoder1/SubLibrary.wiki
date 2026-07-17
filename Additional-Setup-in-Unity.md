## Movement Setup
To make the sub able to move, you'll need to add a power source as a child of the prefab root. This can be something like an EnergyMixin, or a custom implementation if you want to do that.<br>
When assigning the `storageRoot` variable on EnergyMixins or when using `ChildObjectIdentifier`s in general, make sure to use the `ChildObjectIdentifierFix` to set a GUID on the identifier.

## Live Mixin Setup
Your LiveMixin will also need a LiveMixinData. This can be accessed by going to the `Project` tab, right clicking, and going to Create->Subnautica->LiveMixinData<br>
<img width="341.5" height="521.5" alt="Preview of where the LiveMixinData is in the create menu" src="https://github.com/user-attachments/assets/da403d39-2231-412a-a708-0c40cdc94c49" />

You can set all the toggles to false, except for `BroadcastKillOnDeath` which needs to be true, and `InvincibleInCreative`, which is recommended to be set to true. The max health can be whatever you want.<br>
<img width="527" height="482" alt="An example LiveMixinData" src="https://github.com/user-attachments/assets/f37dd8d2-63fb-4ed7-9327-5611133b1663" />

## Ping Instance Setup
You will need to create and assign a transform for the origin of your sub's ping, and assign it on the `PingInstance` component. It's recommended that this transform be at the center of your sub's model.

## Additional SubRoot setup

You will need to make a transform that you want to be the center of rotation for your sub and assign it to the `subAxis` field on the SubRoot. This transform should also have its forward axis aligned with the front of the sub.

You need to make a GameObject with a `CustomEngineSFXManager` component on it somewhere on your prefab and assign it to the `engineRPMManager` field on your `SubControl` script to add movement SFX.<br>
Here's an example of the SFX manager from the Prototype:<br>
<img width="584" height="788" alt="Example EngineSFXManager setup" src="https://github.com/user-attachments/assets/b04761b4-2730-4f79-ad31-2bfa69d4addb" />

The volume over speed curve:<br>
<img width="616" height="382.5" alt="Example volume over speed curve" src="https://github.com/user-attachments/assets/169f92f8-bdf1-4c68-a511-fad659e0b4ff" />

The pitch over speed curve:<br>
<img width="615" height="377" alt="Example pitch over speed curve" src="https://github.com/user-attachments/assets/a4cb9cc0-cdae-491d-b232-5e2b8b34d6c6" />

If you want to use the Prototype for more examples, the source code is available for free here: https://github.com/Indigocoder1/PrototypeSub



