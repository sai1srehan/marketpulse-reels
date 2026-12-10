# Your Google Flow videos

Upload finished videos here: **Add file > Upload files** (MP4, up to 25 MB each on the GitHub website), then **Commit changes**.

- Every slot (6:47 AM, 12:47 PM, 4:47 PM, 9:47 PM India time) posts the **next** video, in name order.
  Name them `01-...mp4`, `02-...mp4`, ... to choose the order. 4 videos = 1 day.
- A story made of several Flow clips: put the clips in their own folder, e.g. `05-rabbit/1.mp4`, `05-rabbit/2.mp4`. They are joined in order.
- Caption (optional): a text file with the same name, e.g. `01-rabbit.txt` (or `caption.txt` inside a story folder):
  ```
  నిజాయితీ కుందేలు
  బుజ్జి కుందేలు తోటలో మెరిసే పెన్సిల్ చూసింది...
  నీతి: నిజాయితీ ఎప్పుడూ మంచి పేరు తెస్తుంది.
  ```
  Line 1 = title, then the story caption, and a line starting with `నీతి:` = the moral.
  Without a text file, Gemini watches the video and writes the Telugu title and caption.
- Hashtags are added automatically. A posted video is removed from this folder.
- When the folder is empty, the bot goes back to the free Kaggle animated reels.
- To post one right now: **Actions > Telugu story Reel > Run workflow**, format **flow**, dry run unticked.
