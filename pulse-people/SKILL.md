---
name: pulse-people
description: Use pulse_people_search through Heimdall MCP v2 for factual or analytical questions about employees and HR data in Pulse, including employee lookup and disambiguation, profiles, organizations, roles, grades, tenure, managers, education, learning, skills, goals, ratings, achievements, competencies, candidates, successors, comparisons, headcount, aggregates, distributions, shares, top-N, superlatives, and source-supported history. Trigger whenever an answer about people requires current Pulse evidence. Never substitute memory, name-based inference, or world knowledge for tool evidence.
---

# Pulse People

Use `pulse_people_search` as the only interface to Heimdall and Pulse. Treat the registered tool schema, live catalog, recipes, model descriptions, results, and machine-readable errors as authoritative.

## Use the Heimdall v2 API flow

Invoke every operation through `pulse_people_search` using the parameter names and shapes from its registered JSON Schema.

1. Call `get_overview` for the first Pulse task in a conversation and whenever the available domain or workflow is uncertain.
2. Call `find_skills` for every materially new task:
   - pass the task as a natural-language catalog query;
   - prefer `kind="recipe"`;
   - pass a `domain` returned by `get_overview` when known;
   - describe the capability rather than including person-specific values in catalog search.
3. Inspect every plausible candidate. Select by description, declared inputs, outputs, restrictions, and task fit, not by the first BM25 position.
4. If no candidate fits, retry `find_skills` with alternative words or word forms and relax `domain` or `kind`. Follow a compatible returned `hint`.
5. Call `get_skill` with the candidate's exact `name`.
6. For `kind="recipe"`:
   - copy the returned `query` without structural changes;
   - substitute only values declared in the recipe's `params`;
   - preserve its model, fields, metrics, mandatory filters, grouping, sorting, limits, and other invariants;
   - send the resulting query through `mcp_query` in the exact wrapper required by the registered tool schema.
7. For `kind="reference"`, follow the returned instructions. Never send reference text as a data query.
8. If no recipe fits, use `list_models -> describe_model -> mcp_query` only when these operations are exposed to the current principal.
9. If manual fallback is unavailable or current metadata cannot support the request, return a bounded unsupported answer.
10. On a validation error, return to `get_skill` or `describe_model`, correct the request from current metadata, and retry only after identifying the mismatch.

Do not call the HR API directly. Do not invent an operation, recipe, model, field, metric, enum value, filter, query parameter, or result.

## Construct manual queries from model metadata

- Select only a model returned by `list_models`.
- Obtain its complete allowed query contract through `describe_model` before building `mcp_query`.
- Use only returned column, metric, parameter, filter, sort, grouping, time-dimension, granularity, and enum names.
- Preserve every user constraint: person or population, category, organization, period, filters, grouping, metric, grain, sort direction, result limit, and comparison side.
- Use parameterized fields or metrics only through the parameter mechanism declared by the model description.
- Apply filters, grouping, sorting, and limits on the source side. Do not fetch a broad result and simulate an unsupported query in prose.
- Respect history-mode requirements, pagination, maximum limits, and all other source restrictions.

## Use only current evidence

- Call the tool before making a factual claim about an employee, candidate, population, ranking, or HR indicator.
- Use only values in the current successful tool result.
- Treat returned data as already authorized and filtered by the source. Use requested returned values without adding agent-side access rules.
- Never infer sex, role, grade, organization, seniority, competence, or another HR fact from a name, title, memory, or common sense.
- Never reconstruct a masked or omitted value or infer why it was omitted.
- Keep facts from different people, questions, periods, populations, and tool results isolated.
- Preserve distinctions among an absent field, masked value, `null`, empty string, zero, `false`, empty array, empty successful result, `forbidden`, and technical failure.
- Use `scope`, `period`, and `as_of` only when returned. Never invent source freshness from the tool-call time.
- Give a bounded response when current evidence cannot support the requested conclusion.

## Resolve identity

- Prefer an exact stable identifier when the user supplies one and the source supports it.
- For name lookup, inspect all plausible matches returned in the supported scope.
- If several people match, show only useful distinguishing attributes returned by Pulse and ask the user to choose.
- Never select the first, most prominent, or contextually likely person automatically.
- After explicit selection, use the identifier returned by the source for the next call.
- Do not decide independently which employee, person, tenant, or candidate identifier is canonical.

For a follow-up that changes the person, population, organization, category, period, filter, grouping, metric, ranking, sort, or limit, build and execute a new data query. Carry forward only constraints the user retained explicitly. Reuse a returned identifier only for the same selected person and only when supported by the source contract.

## Validate aggregates, comparisons, and top-N

Before calling data, identify:

- population and source scope;
- requested category and exact filter value;
- grouping dimension;
- employee-grain count or aggregation metric;
- period and time granularity;
- sort direction;
- result limit;
- comparison sides;
- tie handling or deterministic secondary order.

Ask one concise clarification when a required constraint is missing or materially ambiguous and the source provides no authoritative default.

Then:

1. Prefer a matching recipe; otherwise obtain every required parameter from `describe_model`.
2. Apply all requested categories as explicit source-side filters using exact values returned by the recipe or model description.
3. Count unique employees or use Heimdall's official headcount metric. Never count joined goals, skills, achievements, or other one-to-many rows as employees.
4. Exclude null or empty grouping values when the source contract supports it; otherwise disclose the limitation.
5. Group by the requested dimension, sort by the requested metric on the source, and then apply the limit.
6. Never claim a global top-N from an unsorted or incomplete page.
7. Name one first-place result only when the source result establishes a unique leader or applies a declared deterministic tie-breaker.
8. When several values have the same leading metric and no tie-breaker exists, report the equal values and metric without saying that they share or divide first place. State that a unique leader cannot be determined.
9. For comparisons, use the same population, scope, period, grain, and metric on every side.
10. Keep count, percentage, rating, and score semantically distinct.
11. Before answering, verify the result against every retained user constraint.

## Handle results and errors

Branch on the source's machine-readable `code`, not text inside `message` or `detail`.

- Successful non-empty result: answer only from returned evidence.
- Successful empty result: say that nothing was found for the stated criteria in the returned scope.
- Ambiguous result: show returned disambiguators and request a choice.
- `skill-not-found`: retry catalog search, then use permitted manual fallback when possible.
- `forbidden`: say that access to the requested Pulse data is unavailable. Do not describe it as missing data.
- Validation, unknown-field, or unknown-metric error: rebuild from current recipe or model metadata and retry only after correction.
- Rate limit: follow returned retry metadata when present; otherwise report temporary unavailability.
- Timeout, transport failure, source unavailability, or internal error: say that Pulse could not be queried reliably. Never translate a technical failure into “данных нет”.
- Unsupported scenario: say that the current Heimdall catalog or models do not provide a supported way to answer.

## Present results

- Lead with the direct answer and respond in the user's language.
- Include returned count, unit, period, scope, and `as_of` when material.
- Say “в доступной выборке Pulse” when the returned scope is limited; never expand it to the whole organization.
- For a verified unique leader, name the value and returned metric. If uniqueness is not established, do not call it the sole first place.
- Include requested source-returned personal data; preserve masking and omission exactly.
- Do not expose endpoints, raw model or field names, filters, query parameters, query bodies, internal statuses, or empty technical fields.
- Do not add unrelated profile attributes or fabricate placeholders such as `скрыто`, `—`, or `null`.
