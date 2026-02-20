create a math tutor skillset, refer to Open Code skill official doc on the skill file and directory layout.

# skills
## tutor_create_topic
give any topic and supplement description, this skill will ask questions to clarify the learning scope after do an initial search/research, question like but not limited to:
* student current level/grade
* list sections/scopes in the topic to let user select, or present common combination
all questions should be presented with single/multi select options, and also allows user free input
after topic and scope is defined, create a folder `topics/{topic}`, and create a `scope.md` that based on the section, define 5~15 knowledge points that can comprehensively cover the scopen, for each knowledge point, define standard/strategy how to evaluate the student level to be one of A,B,C,D. Other skills will follow this standard to create quiz to evaluate student's mastery of each knowledge point.


## tutor_evaluate
given a specific topic(if not provided, ask user to select one folder in `/topics`), based on `scope.md`, give 10~20 questions to student so that you can evaluate student level on each knowledge point. Each question should be presented as single-select. And this skill adaptively create question after previous questions are answered. The goal is you can fully evaluate user level for each knowledge point. After this adaptive evaluation, create `topics/{topic}/evaluation.md` logs evaluation results of student level for each knowledge point.

## tutor_practice
given a specific topic(if not provided, ask user to select one folder in `/topics`), based on `evaluation.md`, adaptively and indefinitely create evaluation questions as single-select to student. The goal is to help student increase the mastery level of this topic. Once user says "done" or "end" or "finish" or similar words, conclude this practice and give a summary of pass/fail knowledge points, mastery level changes and update the evaluationto `evaluation.md`
