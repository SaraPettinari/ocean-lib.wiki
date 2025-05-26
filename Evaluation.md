# Evaluation Results of the Running Example

This document presents evaluation outputs for the running example queries. Each section shows the original query and the corresponding generated output (as an esplicative image).

⏰ [Performances](#performances) shows the execution time of each performed step and the number of processed nodes.

---

## 📌 Query 1

**Query Step:**

```python
step1 = AggrStep(aggr_type="ENTITIES", ent_type= "teamId", group_by=["country"], 
        where=None, attr_aggrs=[AttrAggr(name='city', function=AggregationFunction.MULTISET)])
```

**Output:**

![Query 1 Output](./images/query_out_1.jpg)

---

## 📌 Query 2

**Query Step:**

```python
step2 = AggrStep(aggr_type="ENTITIES", ent_type= "playerId", group_by=["role"], 
        where=None, attr_aggrs=[])
```

**Output:**

![Query 2 Output](./images/query_out_2.jpg)

---

## 📌 Query 3

**Query Step:**

```python
AggrStep(aggr_type="EVENTS", ent_type= None, where=None, 
        group_by=[log.event_activity, "teamId","playerId"], 
        attr_aggrs=[AttrAggr(name=log.event_timestamp, function=AggregationFunction.MINMAX),
                    AttrAggr(name="matchId", function=AggregationFunction.MULTISET)])
```

**Output:**

![Query 3 Output](./images/query_out_3.jpg)


> [!NOTE]
> The output displays the EKG after the finalization function has been applied.

---

## Performances

| Step           | #Init Events | #Final Events | #Init Entities | #Final Entities | Query Exec Time |
|----------------|--------------|----------------|----------------|------------------|------------------|
| Step1          | 647300       | 647300         | 560            | 540              | 0.09588193893    |
| Step2          | 647300       | 647300         | 540            | 7                | 0.07541227341    |
| Step3          | 647300       | 0              | 7              | 7                | 12.27258372      |
| Finalization   | 0            | 0              | 7              | 0                | 0.2770760059     |
| Rel Inference  | 0            | 0              | 0              | 0                | 12.04595423      |
