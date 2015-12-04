# General
* **Issues:** [Product (#55)](https://github.com/NoRedInk/Product/issues/55) | [Eng (#9340)](https://github.com/NoRedInk/NoRedInk/issues/9340)
* **Zeplin:** [Screens](https://scene.zeplin.io/project/56213f22f788f40d7ba08f70) | [Project](https://zpl.io/Z2abJSp) (web url because github won't link "zpl:") 
* **Dropbox:** _NoRedInk files/Design/Long Form Content_ (Assets are in _For Eng_; source is in _Source_)
* :droplet:: can drop for MVP

# Passage Screen
**Zeplin screens tagged _passage_**

- [ ] The instructions bar will dock to the top of the screen as the page scrolls down and undock back to the header when the header is visible.
   - [ ] Instructions bar spans the full width of the screen.
- [ ] White-to-transparent overlay both at the top and bottom of the screen to indicate that there is more content offscreen. 
- [ ] Once the passage is scrolled all the way to the bottom (submit button fully visible), the next time it is scrolled up, the button will be docked on the bottom of the screen and will remain docked.
- [ ] If changes are made to dots before leaving the page (going to the tutorial, closing the browser, going back to the dashboard, etc.), those changes should persist on return.
- [ ] Answer Key:
  - [ ] Visible only to teachers.
  - [ ] "Show Answers" transforms all the dots to the correct answers with the correct state.
  - [ ] :droplet: "Hide Answers" will revert back to dots in the state that the teacher left them. 
      - [ ] If it's significantly easier to display the passage as it originally displayed, we can do that for MVP.
  - [ ] Teachers should be allowed to submit while in the mode where they see all the correct answers; they'll just score 100% correct.

# Summary Screen
**Zeplin screens tagged _summary_**

## Summary Bar
**Zeplin screen named _summary\_specs_**

- [ ] Summary bar spans the full width of the screen.
- [ ] Once the summary bar is scrolled to the top of the screen, it will remain docked until the header is scrolled back down.
- [ ] White-to-transparent overlay both at the top and bottom of the screen to indicate that there is more content offscreen. 
- [ ] Each status icon animates in, one at a time from left to right.
- [ ] Each corresponding word/phrase will also change from dots to the correct or incorrect highlight at the same time the status icon animates in (not shown in animated mock below).
- [ ] Progress bar fill animates from left to right to fill the number of correct answers (not shown in animated mock below).
- [ ] Progress bar color corresponds to mastery colors for percentage complete ([#9145](https://github.com/NoRedInk/NoRedInk/issues/9145))
- [ ] Clicking a status icon will pulse the corresponding word/phrase. 
  - [ ] If the word/phrase isn't visible in the viewport, automatically scroll to it.
  - [ ] The pulsing is continuous until it or something else is clicked on.

![animatein](https://cloud.githubusercontent.com/assets/10527520/10650650/755d2784-77ff-11e5-9e64-60f13d0ee006.gif)

## Everything Correct
**Zeplin screens tagged _correct_**

- [ ] Button to return to the dashboard is docked on the bottom of the screen.
- [ ] After all the status icons and highlights are done animating in, animate a large star in the middle of the screen.
- [ ] Clicking any of the correct words/phrases will animate a smaller star. There is no limit to how many times these can be clicked.

![corrects](https://cloud.githubusercontent.com/assets/10527520/10672281/d30aa506-78a3-11e5-8ba0-0ee4783c0b2f.gif)

## Has Incorrects
**Zeplin screens tagged _incorrect_**
- [ ] Clicking any of the correct words/phrases will animate a star.
- [ ] Clicking any of the incorrect words/phrases will open up a remediation modal.
- [ ] Remediation **(5 relevant Zeplin screens tagged _incorrect remediation_)**:
 - [ ] _$blue-dark5_-to-transparent overlay both at the top and bottom of the screen to indicate that there is more content offscreen. 
  - [ ] Lesson:
     - [ ] Your incorrect answer and the correct answer are shown at the top.
     - [ ] Lesson image.
     - [ ] "Try a Similar Problem" button.
 - [ ] Similar problem:
     - [ ] Where do questions come from?

           > Remediation will work identically to now - except it will be based on the code(s) and topic(s) of the structure instead of what would normally be the question. Effectively, you'll see questions from the same code and its counter codes - give or take.
     - [ ] Instructions:
       - [ ] Clicking the help icon will go to the full-screen tutorial page.
          - [ ] When returning from the tutorial, the page should show the modal open to the same question, with the dots reset to the first option (same as current behavior)
     - [ ] Hint button reveals the lesson image below the question.
     - [ ] Answer Key:
        - [ ] Visible only to teachers.
        - [ ] "Show Answer" will show a duplicate sentence with the correct answer below the question being worked on.
           - [ ] If the hint is open, it will show above that. (different than current behavior on short-form) 
        - [ ] "Hide Answer" will hide the duplicate sentence.
     - [ ] If the student gets the answer wrong, go back to the lesson and show the newly incorrect and correct answers. Repeat until student answers correctly.
     - [ ] "Report a Typo" opens the existing typo dialog. Center in the middle of the screen if possible.
- [ ] Once the student answers correctly,
   - [ ] The modal will close itself out.
   - [ ] Previously incorrect word animates up off the screen (probably slower than in the animated mock below).
   - [ ] Correct word animates in. The highlight is just a border, no fill. The rest of the passage will re-adjust itself around the new word (not shown in the animated mock below).
   - [ ] Incorrect status icon animates into the purple check icon. Progress bar moves and increments the correct count.
   - [ ] Clicking the now correct word will show the previously incorrect word.
     - [ ] Clicking anywhere will dismiss.
- [ ] Once all incorrects have been corrected, a docked button to return to the dashboard will appear.
- [ ] If there are still incorrects, after leaving the page (going to the tutorial, closing the browser, going back to the dashboard, etc.), progress should persist upon return. If the modal was open when the student left, the modal should be open upon return to the same question/lesson he was on before.

![rem](https://cloud.githubusercontent.com/assets/10527520/10651599/611e5ca6-7805-11e5-901c-6fb6a20da2ab.gif)

# Assignment Results
**Zeplin screen named _Assignment Results_**
- [ ] Treat each structure as its own question. Use the existing UI for short form content.

# :droplet: Updates to "Show Hint" and "Answer Key" on all short-form content
- [ ] Move the answers so they're above the lesson (between the submit button and the lesson)
- [ ] When the hint is shown, change button text to "Hide Hint"
- [ ] Change text from "Show Key (Teachers Only)" to "Show Answer (Teachers Only)"
    - [ ] When the answer is revealed, change "Show" to "Hide"
    - [ ] If there are multiple answers, pluralize to "Show Answers"