Note: Check for Text Mesh Pro and see if we have it installed

1. Set up New Scene (add backdrop and characters in frame)
2.Set up the following script set as Dialogue Master

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro

public class Dialog : MonoBehaviour

{

public TxtMeshProUGUI textDisplay;
public string [] sentences;
private int index;
public float typingSpeed;

void Start ()
{
StartCoroutine(Type(();
}

IEnumerator Type ()
{
foreach(char letter in sentences [index].ToCharArray())
{
textDisplay.text += letter;
yield return new WaitForSeconds(typingSpeed);
}
}
}

3. Write script, adjusting the size and speed for the dialogue
4. Add continue button as so: