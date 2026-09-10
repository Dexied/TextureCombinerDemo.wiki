Welcome to the **Texture Combiner** wiki!

***
***

# Install plugin

## * Install from FAB

Download the **``TextureCombiner``** plugin from the Epic Launcher (FAB) and enable it in your project:

* <img width="420" height="400" alt="image" src="https://github.com/user-attachments/assets/ecbabb84-fdd1-4843-9bab-6abd7812cd40" />

* <img width="935" height="365" alt="image" src="https://github.com/user-attachments/assets/2aee15a3-57fc-4994-80db-26c5cd9c1e71" />


## * Install from another source

If you downloaded the plugin from another source, place it in your project folder; the path will look like this: **``YourProjectName/Plugins/TextureCombiner``**

***
***

# Quick-Start

Let's put together a simple texture: an image with text overlaid on it.

## * Create TextureCombinerDataAsset

Create a DataAsset inheriting from TextureCombinerDataAsset and name it TCDA_Tutorial.

* <img width="1145" height="746" alt="image" src="https://github.com/user-attachments/assets/8124ba39-b929-4ef9-ad0c-a6b246868362" />

* <img width="620" height="178" alt="image" src="https://github.com/user-attachments/assets/08eaacc1-9bff-4884-abb5-7079e6a0cf70" />

* <img width="471" height="320" alt="image" src="https://github.com/user-attachments/assets/0ba0bde0-dd13-4501-94b3-c3f6977823b3" />

***

## * Working with the editor

* Open **TCDA_Tutorial**, and you will see an editor like this.

* <img width="1581" height="993" alt="image" src="https://github.com/user-attachments/assets/db233bec-5d69-4c19-a758-5a1113a6997d" />

***

* Click on **+Image** and select any texture.

* <img width="306" height="508" alt="image" src="https://github.com/user-attachments/assets/46119971-e447-4da3-8a20-a653c926849f" />

***

* Specify the canvas size and stretch the texture across the entire canvas.

* <img width="914" height="333" alt="image" src="https://github.com/user-attachments/assets/59f85d1b-9e08-4e95-9cfa-5bee54fb6df7" />

* You can resize by dragging the points, and also use the Shift and Alt keys-either individually or in combination.

* <img width="1014" height="907" alt="image" src="https://github.com/user-attachments/assets/a67c4b14-cfcc-4146-87f0-623910ace292" />

***

* Tap +Text and add any text.

* <img width="284" height="103" alt="image" src="https://github.com/user-attachments/assets/4758454f-0585-4d15-a2dc-4c920221179d" />

* <img width="392" height="340" alt="image" src="https://github.com/user-attachments/assets/88723d4a-d97e-4ded-90ec-00585644620f" />

* You can customize the text on the right. You can also resize the text by dragging the control points. Use the Ctrl, Alt, and Shift keys as needed.

* <img width="1117" height="866" alt="image" src="https://github.com/user-attachments/assets/20b9daf9-6bf6-4990-a2ad-3474c69c15cf" />

***

## * Masks

* You can use a texture or text as a mask to create unique images.

*** 

* Let's specify the Mask Role in our text settings.

* <img width="1064" height="804" alt="image" src="https://github.com/user-attachments/assets/76c0b064-9b10-4907-a843-593f6b5f99c2" />

* After this, the layer will become invisible, as it has turned into a mask.

***

* Let's add any other image on top. It will be automatically applied to the mask.

* <img width="326" height="472" alt="image" src="https://github.com/user-attachments/assets/3be9327f-6075-4622-b12d-62cbb852d345" />

* <img width="1158" height="1025" alt="image" src="https://github.com/user-attachments/assets/77ace74d-5cb0-4602-9a81-2122c25b0c93" />

* As we can see, the texture has been applied to the text.

***

## * Effects

* Using effects, we can modify the image within a specific area. Let's add an effect on top.

* <img width="450" height="164" alt="image" src="https://github.com/user-attachments/assets/613f14fb-06ad-4ede-b220-695d8f40ec18" />

* <img width="500" height="272" alt="image" src="https://github.com/user-attachments/assets/1d9ab7b5-7df6-4bb1-9d83-05c4e30fc674" />

* <img width="414" height="560" alt="image" src="https://github.com/user-attachments/assets/e79a7bb3-dea7-43f8-a77a-6d00c0373ef3" />

* <img width="721" height="832" alt="image" src="https://github.com/user-attachments/assets/0177221c-e92b-4662-873d-37afb42d1384" />

* As we can see, our effect has been applied to the entire area.

***

* If you want the effect to apply only to the mask, set the mask's mode to UntilNextMask.

* <img width="507" height="309" alt="image" src="https://github.com/user-attachments/assets/772a8d1c-c027-4648-bad6-6f2b643f46bb" />

* <img width="414" height="279" alt="image" src="https://github.com/user-attachments/assets/d94ab874-ba47-4993-8f7f-58b6d63016ef" />

***

* You can also end the mask zone by specifying "Mask End" in the Mask Role.

* <img width="503" height="262" alt="image" src="https://github.com/user-attachments/assets/40bff8ad-6e8c-4403-8cb0-fe415c11bf41" />

* <img width="415" height="617" alt="image" src="https://github.com/user-attachments/assets/28f6faaf-dcd4-4d30-85bc-8878c661681f" />

* <img width="718" height="804" alt="image" src="https://github.com/user-attachments/assets/7202f7db-aa64-48cc-ae40-45643e2b00bc" />

* Now, all subsequent layers will no longer be applied to the mask.

***

## * Additional mask

* You can apply several masks in a row to achieve a more unique effect. Each subsequent mask complements the previous one.

* For example, let's add a Noise image and use it as a mask.

* <img width="503" height="329" alt="image" src="https://github.com/user-attachments/assets/beda9504-994b-40fb-9ee9-c655cf632667" />

* <img width="415" height="504" alt="image" src="https://github.com/user-attachments/assets/3d78503c-bfa0-47a9-94cf-84f77df61440" />

* Select the texture channels to be used for the mask.

* <img width="853" height="894" alt="image" src="https://github.com/user-attachments/assets/e6651453-d532-4202-87bc-f3f2359c4a5f" />

* As you can see, we now have two masks combined into one (text and noise texture).

***

## * Texture export

* Click Build Textures or Build Normals to build the texture.

* <img width="582" height="146" alt="image" src="https://github.com/user-attachments/assets/d948d7c7-4d87-46f6-9d4b-3de28ad13e5d" />

* <img width="958" height="689" alt="image" src="https://github.com/user-attachments/assets/3d59c4d8-56d0-44a6-a4e7-5a498839ab89" />


***
***


