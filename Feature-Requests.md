- **Buffer Pipe**  
  A pipe to be attached to an inventory that replaces old Crafting Pipe Mk2/3 buffer mechanics, but for every bounced item. That means crafting tasks should use buffers and anything bounced where it may be re-requested soon (tbd).
- **Crafting with fluids as results**
- **Edit Macros on Logistics Disks**
- **Request Pipe for the Logistics Disks only**  
  The GUI should make it very easy to directly request a macro
- **Triggering a Logistics Disks macro request with a Redstone pulse**  
  Sidenote: macro requests should be made possible from the logic system [#1135](https://github.com/RS485/LogisticsPipes/issues/1135)
- **Make power junction's texture facing-aware**  
  The top and bottom sides of the power junction aren't rotated as placed.
- **Cancel Requests**  
  Being able to cancel any unfulfilled requests from a request pipe or request table. Probably Mk2 only.
- **Pause Requests**  
  Pause any auto-crafting and requests (what's going to happen with items in machines? maybe just no re-requesting as long as a request is paused)
- **Request for stock-keeping**  
  Instead of requests going to the request pipe, sort them (maybe have a request table tab for stock-keeping?)
- **TreeSink, TreeAnalyzer and TreeTerminus**  
  Forestry bee/tree add-on!
- **Split stack to split crafting task**  
  Currently when auto-crafting a stack is not split and send to multiple crafting modules/pipes of the same priority
- **Split stacks to provide multiple suppliers**  
  Splits the available items to provide to requesters equally (can be implemented with "Split stack to split crafting task")
- **Have a CC/OC events from peripheral**  
  Wait method? On request succeed/failed/postponed
- **Make providers inventory-aware**  
  Don't multiply the provided items (don't provide from a chest with a supplier?)
- **Have categories of items to sink/...**  
  Possibility to define categories and apply them to item sinks
- **Have an upgrade/pipe/addon to firewall pipe to increase routing cost**  
  Same as with the inventory system connector, but without the inventory system connector
- **Weighted Terminus module**
- **Add hasDestination for item in CC/OC interface**
- **Automatically adjust recipe in crafting pipe when recipe in crafting table changed**
- **Being able to upgrade chassis pipes in place**
- **Special assembly table handling for crafting recipes**  
  Selecting and deselecting the required output
- **More sorting/search options for request pipes**  
  By name, By amount, ascending, descending
- **Search in request pipe with JEI search synchronization**
- **Add the possibility to 'bake' upgrades into pipes and modules in auto-crafting**  
  This would allow stuff like creating opaque pipes or adding speed modules in an automated fashion.
- **Interactive Hud Improvements**  
  Make the HUD interactive with the possibility to disable pipes or cancel requests and maybe configure logic?