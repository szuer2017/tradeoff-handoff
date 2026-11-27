# Answer template

Copy this, fill every line, paste it back as a chat message or as a new file in
the repository. A line left blank is read as "not answered", not as "agreed" -
the local agent will not guess.

If a question is badly posed, write above the block:

```
PREMISE-WRONG Q<n>: <the sentence you object to>
WHY: <one or two sentences>
BETTER-QUESTION: <what should have been asked>
```

and still put `SKIP: premise disputed` on that question's reply line.

If you only have time for part of it, answer `Q1`, `Q7` and `Q8` and write
`DEFERRED` on the rest. That subset changes the most code.

---

```
ROUND: 1
REVIEWER: <model name and version>
REVIEWED_AS_OF: <the as-of date you actually read, not today's date>

--- architecture (Q1)

Q1.reply:
Q1.cost_if_you_disagree:

--- configuration semantics (Q2)

Q2.reply:
Q2.required_key_list_available:
Q2.would_you_take_D_now_instead:

--- exit codes (Q3)

Q3.reply:
Q3.actor_may_choose_retry_or_refuse:
Q3.field_to_add:
Q3.may_a_non_object_document_emit_nothing:   # yes / no, and why

--- path isolation (Q4)

Q4.reply:
Q4.chosen_option:
Q4.deny_families_if_B:
Q4.unverifiable_reason_name_if_B:
Q4.have_you_checked_casefold_and_junction:
Q4.have_you_checked_realpath:

--- provenance (Q5)

Q5.reply:
Q5.chosen_option:
Q5.released_artefact_is_checkout_or_wheel:

--- credential guard (Q6)

Q6.reply:
Q6.chosen_option:
Q6.is_it_called_a_security_boundary_anywhere:

--- report verifiability (Q7)

Q7.reply:
Q7.chosen_option:
Q7.carries_report_version:
Q7.carries_input_digest:
Q7.carries_timestamp_in_digest:

--- enum vocabulary (Q8)

Q8.reply:
Q8.chosen_option:
Q8.which_is_the_bug:
Q8.keeps_ACTUAL_now:
Q8.negative_test_alone_is_sufficient:

--- overall

overall_verdict: <green-but-with-named-risks | stop-and-discuss | premise-level-misread>
stopped_at_question: <n or none>
top_3_risks_ranked_by_expected_loss:
  1.
  2.
  3.
one_recommendation_to_discard:
one_thing_i_misunderstood:
anything_you_want_to_add_without_being_asked:
```
