import React, { useState } from "react";
import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";

export default function ZemyaInvestSite() {
  const [formData, setFormData] = useState({});

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.placeholder]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    await fetch("/api/contact", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(formData),
    });

    alert("Запитването е изпратено успешно.");
  };

  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      {/* Hero Section */}
      <section className="py-20 px-6 text-center bg-white shadow-sm">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-4xl md:text-5xl font-bold mb-6"
        >
          Земеделски инвестиции – Регион Плевен
        </motion.h1>
        <p className="text-lg max-w-2xl mx-auto mb-8">
          Управляваме над 600 декара земеделска земя в региона. Купуваме,
          окрупняваме и препродаваме стратегически.
        </p>
      </section>

      {/* Submit Land Section */}
      <section className="py-20 px-6 max-w-3xl mx-auto">
        <h2 className="text-3xl font-bold mb-8 text-center">
          Изпратете вашата земя
        </h2>
        <form onSubmit={handleSubmit} className="space-y-4">
          <Input placeholder="Вашето име" onChange={handleChange} required />
          <Input placeholder="Телефон (задължително)" onChange={handleChange} required />
          <Input placeholder="Населено място" onChange={handleChange} />
          <Input placeholder="Брой декара" onChange={handleChange} />
          <Textarea
            placeholder="Категория, договор за аренда, допълнителна информация"
            onChange={handleChange}
          />
          <Button type="submit" className="w-full py-6 rounded-2xl text-lg">
            Изпрати за лична оценка
          </Button>
        </form>
      </section>

      {/* Investors Section */}
      <section className="py-20 px-6 bg-white">
        <h2 className="text-3xl font-bold mb-6 text-center">Инвеститори</h2>
        <form onSubmit={handleSubmit} className="max-w-xl mx-auto space-y-4">
          <Input placeholder="Име и фамилия" onChange={handleChange} required />
          <Input placeholder="Телефон" onChange={handleChange} required />
          <Input placeholder="Имейл" onChange={handleChange} required />
          <Textarea
            placeholder="Интерес (брой декара, бюджет, тип имот)"
            onChange={handleChange}
          />
          <Button type="submit" className="w-full py-6 rounded-2xl text-lg">
            Запиши ме като инвеститор
          </Button>
        </form>
      </section>

      {/* Footer */}
      <footer className="py-8 text-center text-sm text-gray-500">
        © {new Date().getFullYear()} Земеделски инвестиции – Плевен.
      </footer>
    </div>
  );
}
