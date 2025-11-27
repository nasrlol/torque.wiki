Implementation of OSHI resource gathering, there is very little information about it's Scala implementation
which forced me to learn how to adapt java libraries to Scala

There wasn't much LSP information either on what methods we were able to call. I ended up solving this by checking out what modules were available for importation and after that checking out they're source code.
<img width="1919" height="1079" alt="modules" src="https://github.com/user-attachments/assets/f37c93ec-cb13-4acb-b80e-df66576158af" />
On the right side you can see the available modules.
https://github.com/oshi/oshi/blob/master/oshi-core/src/main/java/oshi/SystemInfo.java

--- 
documentation
https://github.com/oshi/oshi?tab=readme-ov-file#documentation

