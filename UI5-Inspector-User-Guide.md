UI5 Inspector
=============
The UI5 Inspector is an open source browser developer-tools extension that helps app developers inspect, debug, and analyze web apps built with OpenUI5, SAPUI5, or UI5 Web Components. It runs on Chromium-based browsers (Chrome and Edge).

Key features:
-   Inspect UI5 controls and web components and review their properties, bindings, slots, and events
-   Modify control properties on the fly and see how this affects rendering and behavior
-   Find relevant framework and runtime information for your UI5 app
-   Monitor OData requests, browse the elements registry, and ask an on-device AI assistant about any element

How to get it?
--------------
You can install the UI5 Inspector as a standard extension from the <a href="https://chromewebstore.google.com/detail/ui5-inspector/bebecogbafbighhaildooiibipcnbngo" target="_blank">Chrome Web Store</a> or the <a href="https://microsoftedge.microsoft.com/addons/detail/ui5-inspector/bigfdfbdkhalccmnioefkkpogegbgibo" target="_blank">Microsoft Edge Add-ons store</a>.

Features
--------
Once installed, the UI5 Inspector adds a **UI5** panel to your browser's DevTools (by choosing F12). It becomes active on pages that run UI5. Open your app, press F12, and choose the **UI5** tab.

##### Control Inspector

This tab shows the structure and nesting of the UI5 controls and web components. You can search and filter for specific controls and show or hide the control's namespace and attributes in the tree.

Hovering over a specific branch of the tree highlights the corresponding element in the app. Additionally, you can right click on any element in the app and select *Inspect UI5 element*. This automatically selects it in the tree so you can review it directly.

You can view and edit the set and inherited properties of the selected element, and inspect its bindings, aggregations, slots, and declared events. Property changes are validated against the framework and rendered on the fly.

**Note:** Errors from incorrectly set values are displayed in the browser's console.

##### Application Information

In this tab, you can see overall information for your app – for example, the exact framework version you are running, the version of your browser, and the app URL. The loaded libraries are listed as well; the full list of libraries and the loaded modules are collapsed by default. For UI5 Web Components apps, you also see the detected runtimes, OpenUI5 interop status, and the registered component tags in use on the page.

##### OData Requests

In this tab, you can monitor your app's OData calls directly in the DevTools panel. Sort requests by name, method, or status, and inspect the response body with syntax highlighting.

##### Elements Registry

In this tab, you can browse every registered UI5 control in the app – including ones not currently rendered on screen. Search and filter by control type or ID, hover to highlight the control on the page, and drill into the XML view and controller bound to each view.

##### AI Assistant

In this tab, you can ask plain-language questions about the selected control or web component. The assistant automatically sees its properties, bindings, events, and slots – plus console errors from the inspected page – so there is no copy-pasting. It is powered by Chrome's built-in on-device AI (Gemini Nano): no API key, no external service, and no data leaves your device.
