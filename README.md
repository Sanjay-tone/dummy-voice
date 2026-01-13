# dummy-voice
import React, { useEffect, useState } from "react";
import { Table, Input, Select, Button, Tag } from "antd";
import axios from "axios";
import dayjs from "dayjs";

const { Option } = Select;

// ✅ Injected from Lambda (index.mjs)
const API_URL = window.__APP_CONFIG__?.API_URL;

const VoicemailDashboard = () => {
    const [data, setData] = useState([]);
    const [loading, setLoading] = useState(false);

    const [searchCustomer, setSearchCustomer] = useState("");
    const [searchQueue, setSearchQueue] = useState("");
    const [statusFilter, setStatusFilter] = useState("");

    // ---------------- FETCH DATA ----------------
    const fetchVoicemailData = async () => {
        if (!API_URL) {
            console.error("API_URL not injected");
            return;
        }

        try {
            setLoading(true);
            const res = await axios.get(API_URL);

            let apiData = [];

            if (Array.isArray(res.data)) {
                apiData = res.data;
            } else if (Array.isArray(res.data?.items)) {
                apiData = res.data.items;
            } else if (typeof res.data?.body === "string") {
                apiData = JSON.parse(res.data.body);
            }

            setData(Array.isArray(apiData) ? apiData : []);
        } catch (err) {
            console.error("API Error:", err);
            setData([]);
        } finally {
            setLoading(false);
        }
    };

    // ---------------- INIT + AUTO REFRESH ----------------
    useEffect(() => {
        fetchVoicemailData();
        const interval = setInterval(fetchVoicemailData, 30000);
        return () => clearInterval(interval);
    }, []);

    // ---------------- FILTER ----------------
    const filteredData = Array.isArray(data)
        ? data.filter((item) => {
              const matchCustomer =
                  item.CustomerNumber
                      ?.toString()
                      .includes(searchCustomer.trim());

              const matchQueue =
                  item.QueueName
                      ?.toLowerCase()
                      .includes(searchQueue.toLowerCase().trim());

              const itemStatus = item.Status || "Pending";
              const matchStatus =
                  statusFilter ? itemStatus === statusFilter : true;

              return matchCustomer && matchQueue && matchStatus;
          })
        : [];

    // ---------------- RESET ----------------
    const handleReset = () => {
        setSearchCustomer("");
        setSearchQueue("");
        setStatusFilter("");
    };

    // ---------------- TABLE ----------------
    const columns = [
        { title: "Customer Number", dataIndex: "CustomerNumber" },
        { title: "Queue Name", dataIndex: "QueueName" },
        {
            title: "Transcript",
            dataIndex: "Transcript",
            ellipsis: true,
            render: (t) => t || "No Transcript",
        },
        {
            title: "Created At",
            dataIndex: "CreatedAt",
            render: (t) =>
                t ? dayjs(t).format("DD-MM-YYYY hh:mm A") : "—",
        },
        {
            title: "Recording",
            dataIndex: "RecordingURL",
            render: (url) =>
                url ? (
                    <audio controls style={{ width: 180 }}>
                        <source src={url} type="audio/mpeg" />
                    </audio>
                ) : (
                    "N/A"
                ),
        },
        {
            title: "Status",
            dataIndex: "Status",
            render: (_, record, index) => (
                <Select
                    size="small"
                    value={record.Status || "Pending"}
                    onChange={(value) => {
                        const updated = [...data];
                        updated[index] = {
                            ...updated[index],
                            Status: value,
                        };
                        setData(updated);
                    }}
                >
                    <Option value="Pending">
                        <Tag color="gray">Pending</Tag>
                    </Option>
                    <Option value="Complete">
                        <Tag color="blue">Complete</Tag>
                    </Option>
                </Select>
            ),
        },
    ];

    return (
        <div style={{ padding: 20 }}>
            <h2 style={{ textAlign: "center" }}>Voicemail Dashboard</h2>

            <div style={{ display: "flex", gap: 12, marginBottom: 16 }}>
                <Input
                    placeholder="Customer Number"
                    value={searchCustomer}
                    onChange={(e) => setSearchCustomer(e.target.value)}
                />
                <Input
                    placeholder="Queue Name"
                    value={searchQueue}
                    onChange={(e) => setSearchQueue(e.target.value)}
                />
                <Select
                    placeholder="Status"
                    allowClear
                    value={statusFilter || undefined}
                    onChange={setStatusFilter}
                    style={{ width: 140 }}
                >
                    <Option value="Pending">Pending</Option>
                    <Option value="Complete">Complete</Option>
                </Select>
                <Button onClick={handleReset}>Reset</Button>
            </div>

            <Table
                columns={columns}
                dataSource={filteredData}
                loading={loading}
                rowKey={(r, i) => r.ContactId || i}
                pagination={false}
            />
        </div>
    );
};

export default VoicemailDashboard;
