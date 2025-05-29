# Illustrative steps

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
